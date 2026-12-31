[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000810-blue)](https://doi.org/10.82901/nemar.nm000810)

# Dataset of NIRS+EEG recordings from healthy subjects performing hand movements and receiving tactile stimulation with mirror (fNIRS subset)

This fNIRS-only subset is a BIDS-NIRS derivative that contains 87 continuous fNIRS recordings from 29 of the 30 healthy participants in the mirror feedback study. It includes light intensities after upstream time interpolation. The SNIRF files contain no EEG or accelerometry.

EEG (21 channels at 250 Hz) and accelerometer data were recorded at the same time as the fNIRS signals. They are in the same MATLAB files of the source release, but were not converted for this dataset. According to its DataCite record, the Figshare release named below holds the EEG and fNIRS data in MATLAB and BIDS format.

## Source

Mikhail R Isaev, Figshare v1, https://doi.org/10.6084/m9.figshare.35179861.v1 (CC-BY-4.0 per the versioned DataCite record). The original conversion used the MATLAB release from [NITRC](https://www.nitrc.org/frs/?group_id=1748), which lists Creative Commons Attribution. The Figshare BIDS and code archives were not used for conversion. Both wavelength arrays and the time vectors match across all 87 usable recordings in the NITRC and Figshare MATLAB archives.

## Scope and tasks


Each participant in `participants.tsv` has one run of each task.

- `task-2h` covers synchronous movements of both hands without a mirror.
- `task-move` covers single-hand movements with mirror feedback.
- `task-stim` covers tactile stimulation with mirror feedback.

For the two mirror tasks, `acq-lh` and `acq-rh` denote the left and right active hand conditions. The 87 event tables contain 8,967 markers. Onsets use the time at each one-based MATLAB motion marker index relative to the first sample. The two movement tasks contain 2,800 bimanual and 2,825 single-hand markers. The stimulation task contains 3,342 markers. The [study methods](https://vestnik.rsmu.press/archive/2025/5/11/content?lang=en) describe how the researchers marked video frames. In the movement tasks, `start` and `end` refer to the participant’s movement. In the stimulation task they refer to the experimenter’s movement. The `sharp` and `soft` prefixes distinguish contact with a hard object and a brush, respectively. Each task’s event dictionary defines its markers.

## Acquisition and conversion

The CortiVision Photon Cap C20 recorded 28 optical channels at two wavelengths. The study team reports linear interpolation to about 5 Hz. The conversion preserved the released time vectors and intensities at 760 and 850 nm. Sampling frequencies in the sidecars range from 3.99219 to 6.00498 Hz. The recording durations in the sidecars sum to 7.0624 hours, including one sample interval after each final timestamp. The elapsed time from first to last sample sums to 7.0576 hours. Each file contains 56 continuous-wave amplitude channels with unspecified units. The paper describes ten physical sources and ten detectors. The conversion uses 28 numbered source and detector pairs as channel indices, in the channel order of the source. These indices do not identify physical optodes. The MATLAB files of the source also hold a montage, the same in all recordings: labels of the 10-5 system and two-dimensional positions for the ten sources, ten detectors and 28 channels. These are flat positions in a 10-5 head scheme, without a unit, and were not measured on the participants. They are listed in `derivatives/fnirs-montage/source_montage.tsv`, together with the source and detector of each channel. NEMAR derived these pairs from the positions, because the source does not name them. The positions in the SNIRF files and optode tables are empty. The montage derivative also records channel labels from the paper.

## File layout

Each `sub-*/nirs/` directory contains the three SNIRF files, recording sidecars, channel tables, event tables, optode table and coordinate metadata. The task-level event dictionaries are in the dataset root.

The conversion scripts are in `code/conversion/`. Earlier checks under `code/review/` and `code/qc/` describe previous revisions. Source comparisons are in `code/references/`. See `derivatives/neuralreport/report.html` for the fNIRS quality report.

## Ethics

[Mokienko et al. (2025), Compliance with ethical standards](https://vestnik.rsmu.press/archive/2025/5/11/abstract?lang=en)

> the study was approved by the Ethics Committee of the Institute of Clinical Psychology and Social Work, Pirogov Russian National Research Medical University (protocol No. 28 dated 23 October 2024). All subjects signed the informed consent to take part in the study.

## Channel Quality Notes

Twelve flat channel records across 9 recordings were marked `status="bad"` (`status_description="flat signal across recording"`) in their respective `*_channels.tsv` tables:
- `sub-08`: channel 48 across all 3 tasks
- `sub-13`: channels 8 and 12 across all 3 tasks
- `sub-19`: channel 54 across all 3 tasks
- Additional flat/partial-flat channel marked bad: `sub-06/nirs/sub-06_task-stim_acq-rh_channels.tsv#48(S24_D24`
- Additional flat/partial-flat channel marked bad: `sub-13/nirs/sub-13_task-stim_acq-lh_channels.tsv#18(S9_D9`
