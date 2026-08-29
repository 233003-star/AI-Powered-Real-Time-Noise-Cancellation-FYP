# Licenses and Dataset Roles

The notebook downloads public datasets from their published sources where technically possible. Users must review and comply with each dataset's current license and citation requirements before publication or redistribution.

| Dataset | Contents | Role | Overlap/leakage handling |
|---|---|---|---|
| LibriSpeech train-clean-100 | Read English speech with speaker IDs | Main clean-speech source and speaker-independent split | Speaker and file hashes are audited; Mini LibriSpeech is not combined by default |
| ESC-50 | Labeled environmental recordings | Noise augmentation and per-source robustness | Original recording IDs are split as units |
| MUSAN | Speech, music, and noise recordings | Only the `musan/noise` subset is used for environmental-noise augmentation | Source recording IDs remain in one split |
| DEMAND | Environmental recordings from real environments | Noise augmentation and robustness | Source recording IDs remain in one split |
| OpenSLR SLR28 | Room impulse responses and noise material | Only paths named by official `rir_list` files are accepted as RIRs | RIR room/source groups are split before augmentation |
| LibriMix/Libri3Mix | Official-recipe mixtures with three simultaneous sources | Bounded official-metadata `test-clean`, 16 kHz, max-mode evaluation subset | Generated only after training; no training or fine-tuning on mixtures |

A dataset license is not automatically a manual-download requirement. The notebook marks `REQUIRES_MANUAL_DOWNLOAD` only when credentials, acceptance, or an unavailable source actually prevents automated acquisition. Failed required downloads are recorded with their error and impact.

Libri3Mix evaluation is deliberately run after the best classifier is loaded and frozen. No class definitions, weights, or preprocessing statistics are changed for that evaluation.

Dataset sources used by the notebook are the official OpenSLR resources for LibriSpeech, MUSAN, and SLR28; the official ESC-50 repository pinned to a reviewed commit; Zenodo record `1227121` for DEMAND; and the official `JorisCos/LibriMix` recipe plus its published Libri3Mix metadata. DEMAND retains its original multichannel recordings in storage; mono conversion applies only when a segment is loaded for the CNN.
