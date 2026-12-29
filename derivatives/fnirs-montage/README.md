# fnirs-montage derivative of nm000810 (tier T7p: positions stated in the dataset's papers)

The converted SNIRF recordings lack physical optode positions. This derivative (geomd0_v35, base commit `b1ff708de9cda9c0dc7374472fcc1fad02d7ab20`, refs/remotes/origin/main of the paper-lane clone) records what the dataset's papers state about its montage, read in the paper round of 11-12 Nov 2026 (evidence file `nm000810.json`, miner A, schema paper_montage_evidence_v1). Raw files are not modified.

## What is written

- `paper_evidence.tsv`: every evidence row of the paper round (DOI, section/table/figure, verbatim quote of at most 300 characters or the figure reading), with the deposit file and line when the quote is in the deposit's `sourcedata/paper/` text, and what each row is used for.
- `paper_placements.tsv` (T7p schema): one row per stated position: optode labels (kind label, role source/detector, `assigned_to` the deposit optode), channel coordinates (kind coordinate, role channel, values as printed) and probe anchors (role probe-region: where the probe sits, not an optode position).
- `paper_channels.tsv`: 28 paper channels with their deposit source/detector and label; their positions are rows of `paper_placements.tsv` (column `placement_row`): kind coordinate (coordinates as printed) or kind label (the channel at the template position of the single 10-05 label the paper gives it). These are positions of **channels**, not optodes, copied as printed ({'n/a': 28}), registered as the paper states: "n/a" (28). They are not converted, not projected onto the scalp and not used to place optodes.

## Positions from the source files (`source_montage.tsv`)

This table was added by NEMAR on 2026-12-28. It holds the montage stored in the MATLAB files of the source: labels and positions of the 10 sources, 10 detectors and 28 channels, the same in all 87 recordings.

- The positions are flat, two-dimensional positions in a 10-5 head scheme. The source states no unit or coordinate system, and there are no landmarks. They were not measured on the participants.
- The source files do not name the source and detector of a channel. NEMAR derived these pairs: exactly 28 source-detector pairs are direct neighbours, and each channel lies at the midpoint of one of them.
- Do not use the positions to calculate source-detector distances.
- The SNIRF files and optode tables are unchanged. Their source and detector numbers still count channels, not physical optodes.

## Numbering

- Tie between the paper's optode/channel numbers and the deposit's S/D indices: **explicit_in_deposit** (evidence file), counts agree with the deposit: True.
- Notes of the evidence file: Paper found by search (the earlier revision lacked a paper link): Bulletin of RSMU 2025, 30 healthy volunteers, NIRS recordings of 29 available (deposit: 29 subjects), mirror-feedback hand-movement/tactile blocks, CortiVision Photon Cap C20 10x10; the NITRC dataset DOI 10.25790/bml0cm.202 names the same authors' dataset. The paper's 28 channel labels (E1) are in the same order as the source files' fNIRS.montage.chan_lab (E2), and the deposit's S<k>_D<k> are channel k in that order (README), so channel k = label k. Labels are channel positions (10-5 points between optodes), not optode positions; source/detect

## Papers

- Neurophysiological markers of the illusion caused by the mirror visual feedback (doi 10.24075/brsmu.2025.052; role original_study; read: oa_pdf; licence CC-BY (Bulletin of RSMU, diamond OA)).
- Dataset of NIRS+EEG recordings from healthy subjects performing hand movements and receiving tactile stimulation with mirror (NITRC dataset DOI landing page) (doi 10.25790/bml0cm.202; role other; read: oa_html; licence Attribution (NITRC)).

## Positions are approximate

- Tier T7p (heuristic): positions are template positions of 10-10/10-5 labels stated in the papers, not measured.
- Transform: none. Label rows are the standard_1005 template positions of the stated labels; coordinate rows are as printed.
- Left/right: each label row lies on the side of its stated label; coordinate rows keep the sign printed in the paper.
- This README was rewritten by geomd0_v44, and NEMAR later added the section on `source_montage.tsv`, that table with its JSON file, and an entry in `dataset_description.json`. Every other file is byte-identical to the geomd0_v35 tree with manifest `777aae54147319beed2b9ac9580d12355d35ae1ec58b652b31ecb543b5ce3010`.

## Space

fsaverage MRI (FreeSurfer surface RAS) coordinates in millimetres. fsaverage's talairach.xfm is the identity, so these are also MNI305 coordinates; MNI152 coordinates reported by a source were used as reported (MNI152 and MNI305 differ by a few millimetres).
