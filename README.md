[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001606-blue)](https://doi.org/10.82901/nemar.nm001606)

# Revisiting Your Memory: Human EEG during Resting Baseline and Autobiographical Recall (EEG-AffectiveMemory dataset)

BIDS raw EEG subset of the EEG-AffectiveMemory release, pinned at https://huggingface.co/datasets/kwonjoon/Revisiting-Your-Memory/tree/ad9dd4e72bca91773894938e7ff37e7a79c79a1d. The upstream release states CC-BY-NC-4.0 and identifies 10 human participants.

## Dataset at a glance

- 9 subjects: `sub-01` to `sub-06`, `sub-08` to `sub-10`
- 16 BrainVision recordings (`.vhdr`), with 0 session subdirectories
- Sampling rate: 500 Hz
- 23 channels per recording: 19 scalp `EEG` (uV), `EXT` (`MISC`, uV) and 3 accelerometer axes `X`, `Y`, `Z` (`MISC`, mm/s^2)
- System: Neuroelectrics Enobio 20; 60 Hz mains (upstream `.info` files)
- Total recording duration: 2580 s (0.716667 hours)

## Included scope

This deposit converts every EDF file in the pinned release: 16 raw recordings from 9 participant labels. Task key: `baseline` is the upstream `base` recording; `memoryrecall` is the upstream `task` autobiographical memory-recall recording. Seven subjects have both tasks; `sub-04` and `sub-05` have baseline only.

The conversion stored the EDF samples as BrainVision float32 without additional filtering, resampling or rereferencing. The BrainVision headers specify µV for the 19 scalp channels and EXT, and mm/s^2 for the three motion axes. The acquisition reference is unspecified in the available documentation, so EEGReference is n/a. The 23 channel names are identical across all 16 recordings. Nineteen channels are scalp EEG. `EXT` is the amplifier's external input. `X`, `Y`, `Z` are the accelerometer axes; the upstream `.info` files give a native accelerometer rate of 100 Hz, and the upstream EDF stores them at 500 Hz. Their values are those of the upstream EDF, whose header labels them mm/s^2, but they are not calibrated: in the six recordings compared, the median of the dominant axis (Y) is about 1300 times smaller than in the matching upstream `.easy` file (about -7 against about -9000 mm/s^2). Use these axes for relative movement only. `EXT` is constant in 14 of the 16 recordings. `P8` holds one constant value throughout the memoryrecall recording of `sub-08` and is marked bad there; its baseline recording has a signal. The upstream EDF header lists a 0.1 Hz high-pass for the EEG channels; this conversion added no filter. No acquisition date or source EDF identity header was copied. All 16 deposited BrainVision signal files have distinct SHA-256 checksums.

## Tasks and events

Kwon et al. (Section 3.1) describe eyes-closed rest for signal quality calibration and eyes-closed autobiographical recall. During recall, participants held key 1 for positive affect, key 3 for negative affect and neither key for neutral affect.

Read the event annotations from the BIDS `*_events.tsv` files. The BrainVision `.vmrk` files contain no marker entries. The upstream trigger table defines `Trigger#7` as start and `Trigger#9` as finish. These triggers occur inside the recording and do not mark the first and last samples.

- All seven recall tables contain both triggers and include affect events coded as `Trigger#1` (positive) or `Trigger#3` (negative). The rows record individual triggers with zero duration. They do not specify how long a key was held.
- Eight baseline tables contain only a start trigger. The other baseline (`sub-02`) has no event table or event sidecar.

## Omitted scope

The source lists 20 raw recording sets across 10 participants. Four sets lack an EDF file. The upstream `.easy`, `.nedf`, `.info`, preprocessed EEGLAB, normalized CSV, decoded matrices, participant-authored memory text, sketches/images, spreadsheet, and repository illustrations are not included. This prevents inclusion of redundant derivatives, unread native formats, or potentially identifying autobiographical material. The source describes 10 participants, but `sub-07` has no EDF files in the pinned release; `sub-04` and `sub-05` have baseline EDF only. Those labels/recordings are therefore outside this EDF-only subset. No participant crosswalk or demographics were added.

## Directory layout

```
.bidsignore
.gitattributes
.gitignore
.nemar/
  metadata.json
CHANGES
LICENSE
README.md
dataset_description.json
participants.json
participants.tsv
derivatives/
  neuralreport/
    README.md
    dataset_description.json
    report.html
    summary.json
sub-01/
  sub-01_scans.tsv
  eeg/
    sub-01_task-baseline_channels.tsv
    sub-01_task-baseline_eeg.eeg
    sub-01_task-baseline_eeg.json
    sub-01_task-baseline_eeg.vhdr
    sub-01_task-baseline_eeg.vmrk
    sub-01_task-baseline_events.json
    sub-01_task-baseline_events.tsv
    sub-01_task-memoryrecall_channels.tsv
    sub-01_task-memoryrecall_eeg.eeg
    sub-01_task-memoryrecall_eeg.json
    sub-01_task-memoryrecall_eeg.vhdr
    sub-01_task-memoryrecall_eeg.vmrk
    sub-01_task-memoryrecall_events.json
    sub-01_task-memoryrecall_events.tsv
sub-02/ ... sub-03/ ... sub-06/ ... sub-08/ ... sub-09/ ... sub-10/
  (same layout as sub-01 except for the two absent baseline event files for sub-02)
sub-04/
  sub-04_scans.tsv
  eeg/   (baseline recording only, same file pattern as sub-01 baseline)
sub-05/
  sub-05_scans.tsv
  eeg/   (baseline recording only, same file pattern as sub-01 baseline)
```

Each `sub-XX/` folder has a `sub-XX_scans.tsv` at its root, listing that subject's `.vhdr` files under `eeg/`. `derivatives/neuralreport/` holds an automatically generated quality-control report (`report.html`, `summary.json`); it contains no recordings. There are no `sourcedata` or `code` directories. `participants.tsv` lists the 9 participant labels, and `participants.json` describes its one column.

## Source

Source: https://huggingface.co/datasets/kwonjoon/Revisiting-Your-Memory/tree/ad9dd4e72bca91773894938e7ff37e7a79c79a1d. Dataset authors: Joonwoo Kwon, Heehwan Wang, Jinwoo Lee, Sooyoung Kim, Shinjae Yoo, Yuewei Lin, Jiook Cha. The release cites Kwon et al. (2025), *Revisiting Your Memory: Reconstruction of Affect-Contextualized Memory via EEG-guided Audiovisual Generation*, arXiv:2412.05296.

## Licence

The dataset card lists CC-BY-NC-4.0 (see `LICENSE`) and includes the following instruction for human data.

> Use them for research only and do not attempt to identify participants.

## Ethics

The companion paper (Kwon et al., 2025, arXiv:2412.05296, Section 3) states: "All participants provided written informed consent before the experiments. All procedures were approved by the Institutional Review Board of Seoul National University." The second sentence is recorded in `dataset_description.json` as `EthicsApprovals`.
