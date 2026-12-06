[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001311-blue)](https://doi.org/10.82901/nemar.nm001311)

# Distinct Frontal Lobe Subregions Mediate the Emergence and Reporting of Visual Consciousness

## Overview

Raw 2,000 Hz 64-channel scalp electroencephalography (`63` `EEG` + `1` `EOG`, ANT Neuro `eego mylab` amplifier with `waveguard 64` cap, online `Cz` reference, `GND` ground, `50 Hz` line frequency) recorded from all `30` enrolled healthy adults (`15` female, `15` male; ages `19–26` years) across five sequential visual consciousness sessions comparing **no-report** and **report** peripheral fearful-face detection paradigms (`262` continuous recording runs, `23.1282` hours total), unified and curated into completely de-identified BIDS-EEG BrainVision (`IEEE_FLOAT_32`) format from the two companion Mendeley Data V1 releases (`doi:10.17632/5wc7rpzjby.1` [`eeg1.zip`, `behavior.zip`, `Subjects_information.xlsx`, `Description.txt`] and `doi:10.17632/n4cbpv9g69.1` [`eeg2.zip`]; Yan Zhang, Xiarong Li, Zhenlan Jin, Junjun Zhang, and Ling Li, *NeuroImage*, 2026, `10.1016/j.neuroimage.2026.121964`).

## Cohort, Five-Session Paradigm, and Upstream Two-Part Inventory (`Mendeley Data V1`)

- **Unified 30-participant cohort (`sub-01`–`sub-30`) & strict de-identification**: Upstream split the `30` raw ANT Neuro `.cnt`/`.evt` recordings across two linked Mendeley Data V1 repositories (`10.17632/5wc7rpzjby.1` `eeg1.zip` [`16` participants] and `10.17632/n4cbpv9g69.1` `eeg2.zip` [`14` participants]) due to per-archive size limits. All `30` participants are combined here in exact enrollment order (`1..30` -> `sub-01..sub-30`), stripping participant names/initials and acquisition dates from filenames, binary headers, and metadata tables. (In *NeuroImage* 2026 Sec. 2.4, `30` adults were recorded and `27` entered final ERP/searchlight analyses after excluding `2` for unbalanced conscious/unconscious trial counts and `1` [`sub-03`] for incomplete/malfunctioned EEG acquisition; all `30` raw participant recordings deposited upstream are preserved here.)
- **Five-session structure (`262` runs)**:
  1. `ses-threshold` (`task-threshold`, `1` block): QUEST adaptive staircase calibration (`10` red-fixation + `40` fearful face trials in a participant-specific counterbalanced quadrant recorded in `participants.tsv` `threshold_face_quadrant`) estimating each participant's `50%` conscious face-detection contrast threshold.
  2. `ses-noreportpractice` (`task-noreport`, `1` block): Practice block (`10` red-fixation, `12` high-contrast [`0.8`] face, `3` null trials).
  3. `ses-noreport` (`task-noreport`, `3` blocks [`run-01..03`] of `20` red-fixation, `24` near-threshold [`threshold + 0.075`] face, and `6` null trials each): Main no-report session in which participants responded via spacebar only to `100 ms` red-fixation targets and made no behavioral report to `50 ms` face stimuli.
  4. `ses-reportpractice` (`task-report`, `1` block): Report practice block (`5` red-fixation, `12` face, `3` null trials).
  5. `ses-report` (`task-report`, `3` blocks [`run-01..03`] of `10` red-fixation, `20` adaptively thresholded face, and `10` null trials each): Main report session in which participants responded via spacebar to red-fixation targets and pressed `F` (left visual hemifield) or `J` (right visual hemifield) upon consciously perceiving a face stimulus.
- **Documented participant-specific acquisition notes (`Description.txt`)**:
  - `sub-01` and `sub-02` (`5` runs each): Per `Description.txt` Note (1), EEG for both `ses-noreport` and `ses-report` was recorded continuously as a single file per session rather than 3 separate block files, and `ses-report` included `20` red-fixation trials per block.
  - `sub-03` (`9` runs): Per `Description.txt` Note (2), an EEG equipment malfunction affected recording during `ses-threshold`, `ses-noreportpractice`, and `ses-noreport`. Short/truncated block files in upstream `.cnt` archives: `sub-11_ses-noreport_task-noreport_run-03 (9.84s)`.
- **Non-EEG companion files**: Proprietary SR Research EyeLink `.edf` eye-tracking files (`Eyelink.zip`) and separate MATLAB Psychtoolbox behavioral logs (`behavior.zip`, whose stimulus/response events are already embedded synchronously as hardware triggers in `*_events.tsv`) are omitted from the BIDS-EEG tree and remain accessible at `10.17632/5wc7rpzjby.1`.
- **Authors note**: Mendeley Data V1 lists depositor `Yan Zhang` under `contributors`, while the companion *NeuroImage* (2026) study is authored by Yan Zhang, Xiarong Li, Zhenlan Jin, Junjun Zhang, and Ling Li (`10.1016/j.neuroimage.2026.121964`).

## Channels and Event Trigger Key (`Description.txt`)

- **Channels (`63` `EEG` + `1` `EOG` = `64` channels at `2000 Hz`)**: International 10-10 `waveguard 64` scalp montage (`Fp1`–`Oz`, including `M1`, `M2`, `Cz` online reference) plus `EOG`, converted from raw ANT Neuro `.cnt` into date-scrubbed `IEEE_FLOAT_32` BrainVision (`.vhdr`/`.eeg`/`.vmrk`) in `µV`.
- **Events (`262` of `262` runs contain annotations; `16785` total markers: `0006` (`10`), `0008` (`20`), `0009` (`10`), `0016` (`11`), `0018` (`3`), `0019` (`6`), `16` (`3345`), `18` (`991`), `19` (`999`), `255` (`2`), `6` (`3469`), `8` (`5808`), `9` (`1599`), `impedance` (`512`))**:
  - `6` / `0006`: Red-fixation target stimulus onset (`100 ms` duration; `markred-fixation`; one report block recorded 4-digit zero-padded trigger strings `0006`–`0019`)
  - `8` / `0008`: Peripheral CFAPS fearful face stimulus onset (`50 ms` duration in `10 Hz` dynamic random-dot noise; `markface`)
  - `9` / `0009`: Null/baseline stimulus trial onset (`markbaseline`)
  - `16` / `0016`: Spacebar keypress response to red-fixation target (`contentToKeep_res_space`)
  - `18` / `0018`: `F` keypress response indicating conscious face perception in left visual hemifield (`contentToKeep_res_F`)
  - `19` / `0019`: `J` keypress response indicating conscious face perception in right visual hemifield (`contentToKeep_res_J`)
  - `impedance`: ANT Neuro `eego mylab` amplifier impedance check marker
  - `255`: Raw trigger code `255` (`2` occurrences; not documented upstream)

## Ethics and Provenance

- **Ethics Approval** (`10.1016/j.neuroimage.2026.121964`, Human ethics statements): "All procedures were conducted in accordance with the Declaration of Helsinki and were approved by the Ethics Committee of the University of Electronic Science and Technology of China (Approval Number: (February 23, 2024) 106,142,024,022,328,012). All participants provided written informed consent after the nature and possible consequences of the study had been fully explained to them."
- **Source Datasets (version-pinned Mendeley Data V1)**:
  - Part 1 (`eeg1`, metadata, behavior): https://data.mendeley.com/datasets/5wc7rpzjby/1 (`10.17632/5wc7rpzjby.1`, Version `1`, `CC-BY-4.0`)
  - Part 2 (`eeg2`): https://data.mendeley.com/datasets/n4cbpv9g69/1 (`10.17632/n4cbpv9g69.1`, Version `1`, `CC-BY-4.0`)
- **Companion Publication**: https://doi.org/10.1016/j.neuroimage.2026.121964

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `nemar-digest neural-report` (`NeuralReport`).

