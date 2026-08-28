# AI-Powered Real-Time Noise Cancellation Adaptive System for Multiple Speaker

## Current scope
This repository contains the Google Colab phase of the FYP. It builds and evaluates a three-class acoustic-condition CNN. It does not perform speaker separation, localization, adaptive filtering, or real-time processing.

Classes:

- `0`: Clean Speech
- `1`: Environmental Noise
- `2`: Noisy Speech

The primary multi-speaker robustness experiment uses three simultaneous speakers. It evaluates the frozen classifier on mixtures; it does not separate the speakers.

## Datasets

- LibriSpeech `train-clean-100`: clean speech and speaker-independent splits
- ESC-50, MUSAN, DEMAND: environmental-noise augmentation and robustness analysis
- OpenSLR SLR28: inspected room impulse responses for reverberation augmentation
- Official-recipe LibriMix/Libri3Mix with `n_src=3`, generated after training and used only for external robustness evaluation

The notebook records acquisition status and does not claim a dataset was used when download or verification fails. A manually mixed held-out LibriSpeech waveform may be shown as an optional sanity check, but it is not the LibriMix evaluation.

## Run in Colab

1. Open `AI_Powered_Real_Time_Noise_Cancellation_FYP.ipynb` in Google Colab.
2. Run cells from top to bottom in a fresh runtime.
3. Mount Google Drive when prompted.
4. Keep `QUICK_TEST_MODE = False` for the full experiment. Use `True` only for debugging and label those results as non-final.

Raw data and temporary processing use `/content/FYP_WORK`; manifests, checkpoints, results, plots, and MATLAB preprocessing configuration use `/content/drive/MyDrive/FYP/`.

## Vercel project page

The repository includes a static project page in `public/`. In Vercel, use the repository root as the Root Directory and leave the Framework Preset as **Other**. The included `vercel.json` serves `public/` as the deployment output; no build command is required.

## Repository layout

- `AI_Powered_Real_Time_Noise_Cancellation_FYP.ipynb`: educational Colab workflow
- `LICENSES_AND_DATASETS.md`: dataset roles, acquisition, licensing, overlap, and leakage notes
- `requirements-colab.txt`: optional package pins
- `colab/OPEN_IN_COLAB.md`: launch instructions
- `.github/workflows/validate-notebook.yml`: JSON and static notebook validation

## Future work

Later phases will investigate multi-microphone processing, RT-GCC-NMF concepts, GCC-PHAT, TDOA, NMF/time-frequency masking, beamforming, MATLAB R2022 integration, LMS/NLMS, and real-time latency. Those components are intentionally not implemented here.
