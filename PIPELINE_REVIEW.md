# EEG → Word Pipeline: Walkthrough & Problem Check

Rough notes, written 2026-11-18 against `main` @ `837139d`, updated 2026-12-01 against `a36f6db`
(see §7 for what changed). They cover the backend pipeline
(`backend/`) and the standalone notebook (`SimEEgN_LTSM_Train (1).ipynb`).

> **About the issue:** I couldn't open the GitHub issue. `aigcu/T2TDataApp` is private and `gh`
> isn't installed here. The problems in §5 come from reading the code and running checks against
> it. If you paste the issue's list, I'll map each item to these findings.

---

## 0. Big picture

```
Recording (browser + OpenBCI) ──► session CSV ──► RealEEGDataset ──► EEGConformer training ──► checkpoints
                                       │                                                          │
                                       └──────────────► predict_session (no preprocessing!) ◄─────┘
```

- 10 words (YES…NEED), each shown for 5 s with 2 s rest between words. A trial is 10 words (`backend/constants.py:15-35`).
- Hardware: OpenBCI Cyton+Daisy, 16 channels at 125 Hz, read through BrainFlow.
- The model is a 10-way single-label classifier. The vocabulary has 11 entries, and index 0 (`<blank>`) is never used as a target.
- There are **two separate model codebases.** The backend uses an EEGNet+Conformer (`backend/model.py`). The notebook uses an EEGNet+BiLSTM with its own loader and its own checkpoint format. They share nothing at runtime.

---

## 1. Loading

### 1a. Recording → CSV (what the data looks like on disk)
| What | Where |
|---|---|
| Serial port auto-detect, BrainFlow connect | `backend/services/eeg_service.py:87-219` |
| Stream thread: polls `get_board_data()` every 4 ms and computes `relative_ms` from the **BrainFlow host timestamp** minus the server `start_time` | `eeg_service.py:264-304` |
| Socket handlers: word_start/word_end timestamps come **from the browser** (`event_data.timestamp`) | `backend/socket_handlers.py:161-243` |
| Event `relative_time_ms` = client timestamp − server `start_time` | `backend/services/session_service.py:71-84` |
| CSV writer: metadata block, blank line, then the header `event,word,word_id,trial,timestamp,relative_time_ms,ch1..ch16`. Every EEG sample opens and appends to the file (one `open()` per sample) | `backend/services/csv_service.py:65-197` |
| Files land in `data/sessions/session_<id>_<name>.csv` (path relative to CWD) | `constants.py:63` |

Notes:
- Event rows and EEG rows are interleaved in **write order**, not timestamp order. EEG arrives in batches from the board buffer, so samples belonging to a word window can be written after that word's `word_end` row.
- The event clock (browser) and the EEG clock (BrainFlow on the server host) are different clocks. On one machine they agree closely. In Docker or with a remote browser, the offset and network latency shift every label window.

### 1b. CSV → training samples
`RealEEGDataset._load_csv`, `backend/model.py:423-500`
- Skips metadata up to the first blank line, then finds the `event,` header.
- Walks the rows **in file order**. `word_start` opens a buffer keyed by (word, trial). Each `eeg_sample` row is appended to every open buffer. `word_end` closes the buffer and turns it into a sample.
- Windows with fewer than 5 rows or an unknown word are dropped. Labels come from the word *name* (`WORD_NAME_TO_ID`), not the app's 0-based `word_id`, which is correct.
- Each window becomes a (16, N) array with N ≈ 625. It is preprocessed (§2), resampled to 256, and stored as (tensor, label) in RAM.
- **Before `1b2b3b6` this step crashed.** `filtfilt` returns a float64 array with a negative stride, and `torch.from_numpy` (`model.py:493`) rejects negative strides. Any window that survived artifact rejection raised an error, the training loop caught it, and the run ended with status ERROR. The fix copies the array to a contiguous float32 array (`model.py:419-421`).

### 1c. CSV → prediction windows (separate implementation)
`TrainingService.predict_session`, `backend/services/training_service.py:519-585`
- Reads the whole CSV into a list of dicts, then for each word_start scans **all** EEG rows and keeps those whose `relative_time_ms` falls in [start, end]. This selects by timestamp, while training selects by file order (1b).
- If `word_end` is missing, it falls back to a 5000 ms window.

### 1d. Notebook loader
Notebook cell 0, class `RealEEGDataset` (a different class from the backend one):
- Selects by timestamp like `predict_session`, with no preprocessing.
- Looks in `backend/data/sessions` relative to the notebook's CWD. The output of my local run shows **no real CSVs were found, so it trained on simulated data.** These outputs are only in the uncommitted local copy. The committed notebook has no outputs.

---

## 2. Preprocessing

`RealEEGDataset._preprocess_eeg`, `backend/model.py:401-419` (training only)
1. CAR: subtract the cross-channel mean.
2. Bandpass 0.5–40 Hz, 4th-order Butterworth, `filtfilt`, fs = 125.
3. Notch at 60 Hz with Q = 30. **This does nothing:** at fs = 125 the Nyquist frequency is 62.5 Hz, and the bandpass has already removed everything above 40 Hz.
4. Artifact rejection: drop the whole window if any sample on any channel exceeds ±100 µV.
5. If scipy is missing, the function silently returns the raw data.

Then `F.interpolate(..., size=256, mode="linear")`, `model.py:492-495`.
- 625 → 256 samples means an **effective sampling rate of 51.2 Hz** (Nyquist 25.6 Hz). Linear interpolation has no anti-aliasing filter, so 25–40 Hz content from the passband aliases.

Augmentation, applied per batch during training only (`EEGAugmentation`, `model.py:312-371`):
- Channel dropout (10% of channels), Gaussian noise (2% of RMS), amplitude scaling (0.85–1.15), circular time shift (±15%), and FFT band dropout. Each fires with p = 0.5.
- Circular `torch.roll` wraps the end of the window onto the start, which creates a discontinuity.

---

## 3. Training

### Model: `EEGConformerModel`, `backend/model.py:210-258`
- `EEGNetFeatureExtractor` (`model.py:86-139`): temporal conv with kernel 64, then depthwise spatial conv over all 16 channels, then squeeze-and-excitation, then separable conv. Output is (B, 32, 16).
- Linear projection to 128, then 4 Conformer blocks (FF½ → MHSA → conv k=31 → FF½), mean-pooled over the 32 frames, then a Linear(128 → 11) head.
- The model has about 1.6 M parameters. Real-data counts are 10 words × trials × sessions, so a few hundred windows at most.

### Loop: `TrainingService._training_loop`, `backend/services/training_service.py:234-461`
- Triggered by `POST /api/model/train` (`backend/main.py:220-242`) and run in a daemon thread.
- Dataset: `RealEEGDataset(csv_paths)`. **If that comes back empty, it falls back to `SimulatedEEGDataset(200)` and only prints a message** (`:248-252`).
- Split: `random_split` 80/20 at window level with no seed (`:255-263`).
- Optimizer: a fresh AdamW every run. Scheduler: OneCycleLR stepped per batch (`:280-292`).
- Loss: `FocalLoss` with gamma 0 (label-smoothed CE) or gamma 2 (`model.py:263-307`). Smoothing mass is also spread onto class 0 (`<blank>`).
- Metrics: "accuracy" is **train accuracy on augmented batches**. Validation reports loss only, with no accuracy.
- Checkpoints: `model_best.pth` when val improves, `model_latest.pth` every epoch, `model_epoch_N.pth` every N epochs, all in `backend/` (`:415-433`). Early stopping on val loss (`:445-447`).
- Startup (`:122-128`): loads weights from `model_best.pth`, then `model_latest.pth`, then legacy `model_checkpoint.pth`, using `strict=False`.

### Notebook training (cell 0, `train_model` / `main`)
- BiLSTM produces per-frame logits (B, 32, 11). Targets are `[label] + [EOS]*31`, and `ignore_index=EOS`, so in practice only frame 0 is supervised.
- There is an extra "online update" step for each misclassified sample, decoded with epsilon-greedy at ε = 0.3, so accuracy is partly random.
- 380 epochs on simulated data. The "100% correct" test at the end uses the **same fixed `token_patterns`** the training data was generated from, so it shows the model can memorise a synthetic template. It says nothing about EEG.

---

## 4. Prediction

| What | Where |
|---|---|
| `GET /api/session/{id}/predict` | `backend/main.py:283-292` |
| Window extraction (timestamp-based, **no preprocessing**) | `training_service.py:519-585` |
| `predict_word`: resample to 256, softmax, argmax over classes 1–10 | `backend/model.py:650-683` |
| UI: compares `predicted` vs `word` and shows a per-row match | `Frontend/src/components/ModelDashboard.tsx:92-146` |
| Load a different checkpoint: `POST /api/model/load/{name}` | `main.py:258-264`, `training_service.py:500-515` |

- The in-memory `self.model` is used, which is the same object the training thread is updating.
- The endpoint only checks that a best or latest checkpoint *file exists*. It doesn't check what is actually loaded.

---

## 5. Problems found (checked against the code)

Each item is labelled **Verified** (I ran it), **Code** (confirmed by reading the code) or **Likely** (reasoned, not reproduced).

### 🔴 Critical: predictions are meaningless or broken

1. **Prediction crashes on GPU, and every row shows `<error>`.** *Verified.*
   `predict_word` never moves the input to the model's device (`model.py:667-674`). With CUDA available (it is on this machine), the model lives on `cuda:0`. The call raises `RuntimeError: Expected all tensors to be on the same device…`, and the bare `except` at `training_service.py:570-571` turns it into `"<error>", 0.0` for every word.
   *Fix:* `eeg_tensor = eeg_tensor.to(next(model.parameters()).device)`.

2. **Preprocessing at prediction doesn't match training.** *Verified.*
   Training windows go through CAR, bandpass and rejection. `predict_session` feeds raw samples. Raw Cyton data carries DC offsets in the tens of thousands of µV. In my synthetic check the mean |x| was about 20,000 raw versus about 9.5 after preprocessing, a factor of roughly 2000. Even on CPU, prediction inputs are far outside anything the model saw in training.
   *Fix:* one shared `extract_windows(csv) → preprocess → resample` function used by both training and prediction.

3. **Window selection differs between training and prediction.** *Code.*
   Training buffers by file order (`model.py:446-500`). Prediction selects by `relative_time_ms` (`training_service.py:555-558`). Because EEG is written in batches (§1a), the two give different sample sets for the same word.

4. **The current best model is at chance level.** *Verified.*
   `model_best.pth` has `best_val_loss = 2.334` (epoch 34), and `model_latest.pth` is at epoch 58 with no improvement after that. For 10 balanced classes, chance-level cross-entropy is ln 10 = 2.303, or about 2.40 with smoothing over 11 outputs. The model has learned roughly nothing.
   **This doesn't show that the preprocessed real-data pipeline fails.** Because of the crash described in §1b, these checkpoints could only have come from simulated data (every window rejected, or no windows) or from raw, unfiltered data (scipy missing, so preprocessing was skipped). Real data has never been trained through the full pipeline. Retrain after `1b2b3b6` before drawing conclusions.

5. **Training silently falls back to simulated data.** *Code.*
   If the selected sessions produce zero windows (no EEG, all rejected, or scipy missing plus a bad parse), the run trains on `SimulatedEEGDataset` and **overwrites `model_best.pth` and `model_latest.pth`** (`training_service.py:248-252`). The UI isn't told. This could explain the near-chance checkpoint. Before `1b2b3b6`, a real-data run that kept any windows crashed instead (§1b), so the committed checkpoints come from either this fallback or from unpreprocessed data.
   *Fix:* fail the run, or at least report `data_source: "simulated"` in the status.

### 🟠 High: data and labels

6. **The ±100 µV artifact rejection is too aggressive for 5 s × 16-channel windows.** *Verified (synthetic).*
   One blink or a bad electrode drops the entire window. In my synthetic test 70 of 200 windows were rejected, and the 100 windows with a simulated blink accounted for most of that. Real Cyton data with mediocre impedance will be worse. Nothing logs how many windows are rejected.
   *Fix:* log the rejection count, and reject per channel or interpolate bad channels instead of dropping the window.

7. **Timing assumptions are wrong after resampling.** *Verified (arithmetic).*
   The comments and constants assume 125 Hz over 256 samples, but the model actually sees 5 s squeezed into 256 samples, which is 51.2 Hz:
   - "kern_length 64 = 512 ms" is really about 1.25 s (`model.py:90-101`).
   - `_FREQ_BANDS` (`model.py:51-54`) are bin indices computed for 125 Hz. At 0.2 Hz per bin, "theta 8–16" is really **1.6–3.2 Hz**, "alpha" is 3.2–5.2 Hz and "beta" is 5.2–12.2 Hz. The augmentation removes the wrong bands.
   - No anti-aliasing filter before downsampling, so 25–40 Hz content aliases (§2).

8. **The 60 Hz notch is a no-op.** *Code.* At fs = 125 Hz, 60 Hz is close to Nyquist and already outside the 0.5–40 Hz passband. Harmless, but misleading.

9. **Event clock vs EEG clock.** *Likely.*
   Event times come from the browser (`socket_handlers.py:174-184`) and EEG times from BrainFlow on the server. Any clock skew or latency (Docker, remote browser) shifts the label windows. There is no sync marker and no measured offset.

10. **The validation split leaks and drifts.** *Code.*
    - The split is per window with no seed. Adjacent trials from the same session and participant end up in both train and validation, which inflates validation.
    - The split is redrawn on every run, so `best_val_loss` values from different runs aren't comparable.
    - `_best_val_loss` starts at `inf` on every process start and isn't restored from the checkpoint (`training_service.py:113`, `:317`). The first epoch after a restart **always overwrites `model_best.pth`**, even if it's worse.

11. **Reported "accuracy" is train accuracy on augmented data.** *Code* (`training_service.py:360-377`). There is no validation accuracy and no per-word validation accuracy, so the dashboard can't show generalisation.

### 🟡 Medium: correctness and robustness

12. ✅ **Mostly fixed in `a2a6243`.** ~~`DELETE /api/model/checkpoints/{name}` always fails with a 500.~~ `TrainingService.delete_checkpoint` (`training_service.py:602-610`) now exists. It rejects path traversal and non-`.pth` names, and `main.py:266-272` returns a 404 for a bad or missing name. The UI has Delete buttons for checkpoints and sessions (`ModelDashboard.tsx`). **Still missing:** the backend will delete `model_best.pth` or `model_latest.pth` during a training run. Only the frontend prevents this, by disabling the button while training. Add a backend check that holds `_lock`.

13. **Loading the legacy checkpoint silently does nothing.** *Verified.*
    `backend/model_checkpoint.pth` is the notebook's LSTM checkpoint (keys `feature_extractor.*`, epoch 99). Loading it into the Conformer with `strict=False` matches 0 of 151 keys, yet `load_checkpoint` still returns `epoch+1` as if it succeeded (`model.py:580-601`). The same happens through `POST /api/model/load/model_checkpoint.pth`, which leaves you with a random model presented as loaded.
    *Fix:* check `missing_keys` and reject checkpoints that load (nearly) nothing.

14. **Weights and epoch counter come from different files.** *Code.* On startup the weights load from `model_best` (epoch 34), but `start_epoch` for naming is read from `model_latest` (epoch 58) (`training_service.py:319-320`). Resumed runs continue from the best weights while the numbering continues from latest. Each run also reinitialises the optimizer, so the optimizer and scheduler state saved in the checkpoint is never used.

15. **Prediction and checkpoint loading race the training thread.** *Code.*
    `predict_word` calls `model.eval()` on the shared model. If it runs mid-epoch, the rest of that epoch trains with dropout and BatchNorm updates off, because `train()` is only called at epoch start and after validation. `load_checkpoint_by_name` can also swap weights under a running training loop. Neither path takes `_lock`.

16. **Polling the status endpoint is expensive.** *Code.* `get_status_dict` calls `list_checkpoints()`, which runs `torch.load` on **every** `.pth` file (14 here, about 6 MB each) on every request (`training_service.py:480-498`).

17. **`predict_session` runs in O(words × all EEG rows)** and parses floats repeatedly (`training_service.py:555-558`). For a 100-trial session that is about 875 k rows × 1000 words, so the request will hang. Sort once and bisect.

18. **The CSV writer opens the file for every EEG sample** (`csv_service.py:183`), 125 times a second, holding a lock. It works, but it's fragile on Windows and slow disks.

19. **Class 0 is in the output head and gets smoothing mass**, and training accuracy takes argmax over all 11 classes while prediction excludes class 0. *Code.* Minor. The head should just have 10 outputs.

20. **Unclosed buffers grow until end of file.** *Code.* If a session ends mid-word (no `word_end`), that word's buffer collects every remaining EEG row and is never emitted (`model.py:452-475`).

### 🔵 Housekeeping

21. **14 `.pth` files (about 6.6 MB each) are committed in `backend/`,** and the notebook wrote another `model_checkpoint.pth` (epoch 379) into the repo root, currently untracked. Add `*.pth` to `.gitignore` and use LFS or releases if checkpoints need sharing.
22. **The notebook and the backend have diverged.** The notebook has a different architecture, no preprocessing, a different loader and a different checkpoint format. Its 100% result on synthetic data shouldn't be cited as model performance.
23. **No tests anywhere** for parsing, windowing or preprocessing, which is exactly where items 2, 3, 6 and 7 live.
24. `weights_only=False` on every `torch.load` (`model.py:580`, `:635`): unpickling arbitrary checkpoint files. Low risk today, but worth noting.

---

## 6. Suggested order of fixes

1. Device fix in `predict_word` (#1). One line, and prediction starts returning real output.
2. A single shared window-extraction and preprocessing function for both training and prediction (#2, #3), with rejection counts logged (#6).
3. Error out instead of falling back to simulated data (#5). Persist and restore `best_val_loss` (#10).
4. Resample properly: either keep 125 Hz and crop or pad to a fixed length, or use `scipy.signal.resample_poly`. Then recompute `_FREQ_BANDS` and the kernel sizes (#7).
5. Split by trial or session with a fixed seed, and report validation accuracy (#10, #11).
6. ~~Implement `delete_checkpoint` (#12)~~ (done; add the backend guard during training) and reject empty loads (#13).
7. Get real recordings through the pipeline, run `scripts/parse_session.py` to check sample rate and gaps, and retrain. The current checkpoints are at chance (#4).

---

## 7. Changelog

**2026-12-01**: checked against `a36f6db` (four new upstream commits since `837139d`).
- `1b2b3b6` *Fix negative-stride error in EEG preprocessing*: real-data training no longer crashes after preprocessing. Added the crash to §1b and reframed #4 and #5, since the committed checkpoints never went through the full real-data pipeline.
- `a2a6243` *Completed Session Delete Button* and PR #54: `delete_checkpoint` is implemented, so #12 is mostly fixed and §6 step 6 is updated.
- `4854000` *Update training_service.py*: no effect on the findings.
- `model.py` line references after line 418 moved down by 2 and are updated. `training_service.py` references didn't move.
- Corrections to the original notes: 14 `.pth` files are tracked, not 12 (#16, #21), and the notebook outputs cited in §1d exist only in the uncommitted local copy.
- Still open: #1, #2, #3, #5, #10 and everything else not marked ✅.
