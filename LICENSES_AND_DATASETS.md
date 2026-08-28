# Licenses and Dataset Roles

The notebook downloads public datasets from their published sources where technically possible. Users must review and comply with each dataset's current license and citation requirements before publication or redistribution.

| Dataset | Contents | Role | Overlap/leakage handling |
|---|---|---|---|
| LibriSpeech train-clean-100 | Read English speech with speaker IDs | Main clean-speech source and speaker-independent split | Speaker and file hashes are audited; Mini LibriSpeech is not combined by default |
| ESC-50 | Labeled environmental recordings | Noise augmentation and per-source robustness | Original recording IDs are split as units |
| MUSAN | Speech, music, and noise recordings | Noise augmentation | Source recording IDs remain in one split |
| DEMAND | Environmental recordings from real environments | Noise augmentation and robustness | Source recording IDs remain in one split |
| OpenSLR SLR28 | Room impulse responses and noise material | RIR augmentation only after WAV inspection | RIR and non-RIR files are separated by metadata/inspection |
| Libri3Mix-equivalent | Three held-out LibriSpeech speakers mixed by the notebook | Evaluation-only external robustness test | No training or fine-tuning on mixtures |

A dataset license is not automatically a manual-download requirement. The notebook marks `REQUIRES_MANUAL_DOWNLOAD` only when credentials, acceptance, or an unavailable source actually prevents automated acquisition. Failed required downloads are recorded with their error and impact.

Libri3Mix evaluation is deliberately run after the best classifier is loaded and frozen. No class definitions, weights, or preprocessing statistics are changed for that evaluation.
