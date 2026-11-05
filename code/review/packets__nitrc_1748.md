# Review packet: nitrc_1748

- cid: :nitrc:1748 | family: table | census format: generic:mat | device: unknown | licence: unknown | census hours 7.06 | census participants 30
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/nitrc_1748/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/7c18783a3b/scripts/fnirs_bids (commit 7c18783a3b)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/7c18783a3b/scripts/fnirs_bids/configs/nitrc_1748.json

## Gate report
```json
{
 "id": "nitrc_1748",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 2090,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1827,
   "warning:JSON_KEY_RECOMMENDED": 262,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 87,
  "ok": 87,
  "data_exact": 87,
  "n_times_ok": 87,
  "time_equal": 87,
  "mne_ok": 87
 },
 "events": {
  "expected": 8967,
  "tsv": 8967,
  "src_stim_rows": 8967,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 414,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 414,
 "bytes": 73936825,
 "subjects": 29,
 "hours": 7.062,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 87, 'duplicates_by_fingerprint': 0}; selected 87; ok 87; fail 0; subjects 29 (census measured 30); hours 7.062; subject rules {'regex': 87}
- errors: 0
- first and last recordings (of 87):
  - {"bids": "sub-10/nirs/sub-10_task-2h_nirs.snirf", "n_times_src": 1335, "n_times_out": 1335, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 95, "events_tsv": 95, "events_from": "reader_stim", "fs": 4.98935, "duration_s": 267.57, "pos_dim": 0, "mne_ok": true, "notes": ["time from fNIRS.time", "signal arrays without a probe layout: source/detector indices are the channel numbers", "channel labels in the source (fNIRS.montage.chan_lab, channel order): c5h, fcc3, ccp3, c3h, ccp1, fcc1, c1h, fccz, fc1h, ccpz, c2h, ccp2, cp2h, fcc2, c4h, fcc4, ccp4, c6h, cp1h, cppz, p1h, p2h, ppoz, fc2h, ffcz, f2h, f1h, affz"], "types": {"NIRSCWAMPLITUDE": 56}}
  - {"bids": "sub-10/nirs/sub-10_task-move_acq-rh_nirs.snirf", "n_times_src": 1325, "n_times_out": 1325, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 95, "events_tsv": 95, "events_from": "reader_stim", "fs": 4.98779, "duration_s": 265.649, "pos_dim": 0, "mne_ok": true, "notes": ["time from fNIRS.time", "signal arrays without a probe layout: source/detector indices are the channel numbers", "channel labels in the source (fNIRS.montage.chan_lab, channel order): c5h, fcc3, ccp3, c3h, ccp1, fcc1, c1h, fccz, fc1h, ccpz, c2h, ccp2, cp2h, fcc2, c4h, fcc4, ccp4, c6h, cp1h, cppz, p1h, p2h, ppoz, fc2h, ffcz, f2h, f1h, affz"], "types": {"NIRSCWAMPLITUDE": 56}}
  - {"bids": "sub-10/nirs/sub-10_task-stim_acq-rh_nirs.snirf", "n_times_src": 1950, "n_times_out": 1950, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 114, "events_tsv": 114, "events_from": "reader_stim", "fs": 4.99755, "duration_s": 390.191, "pos_dim": 0, "mne_ok": true, "notes": ["time from fNIRS.time", "signal arrays without a probe layout: source/detector indices are the channel numbers", "channel labels in the source (fNIRS.montage.chan_lab, channel order): c5h, fcc3, ccp3, c3h, ccp1, fcc1, c1h, fccz, fc1h, ccpz, c2h, ccp2, cp2h, fcc2, c4h, fcc4, ccp4, c6h, cp1h, cppz, p1h, p2h, ppoz, fc2h, ffcz, f2h, f1h, affz"], "types": {"NIRSCWAMPLITUDE": 56}}
  - {"bids": "sub-09/nirs/sub-09_task-move_acq-lh_nirs.snirf", "n_times_src": 1235, "n_times_out": 1235, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 95, "events_tsv": 95, "events_from": "reader_stim", "fs": 4.98637, "duration_s": 247.675, "pos_dim": 0, "mne_ok": true, "notes": ["time from fNIRS.time", "signal arrays without a probe layout: source/detector indices are the channel numbers", "channel labels in the source (fNIRS.montage.chan_lab, channel order): c5h, fcc3, ccp3, c3h, ccp1, fcc1, c1h, fccz, fc1h, ccpz, c2h, ccp2, cp2h, fcc2, c4h, fcc4, ccp4, c6h, cp1h, cppz, p1h, p2h, ppoz, fc2h, ffcz, f2h, f1h, affz"], "types": {"NIRSCWAMPLITUDE": 56}}
  - {"bids": "sub-09/nirs/sub-09_task-stim_acq-lh_nirs.snirf", "n_times_src": 1930, "n_times_out": 1930, "n_ch_src": 56, "data_exact": true, "time_equal": true, "events_src": 114, "events_tsv": 114, "events_from": "reader_stim", "fs": 5.00124, "duration_s": 385.904, "pos_dim": 0, "mne_ok": true, "notes": ["time from fNIRS.time", "signal arrays without a probe layout: source/detector indices are the channel numbers", "channel labels in the source (fNIRS.montage.chan_lab, channel order): c5h, fcc3, ccp3, c3h, ccp1, fcc1, c1h, fccz, fc1h, ccpz, c2h, ccp2, cp2h, fcc2, c4h, fcc4, ccp4, c6h, cp1h, cppz, p1h, p2h, ppoz, fc2h, ffcz, f2h, f1h, affz"], "types": {"NIRSCWAMPLITUDE": 56}}
- aggregates over recordings: {'data_exact': 87, 'time_equal': 87, 'mne_ok': 87, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 87, 'events_from_reader_stim': 87}

## Tree (top level + first subject; tree total 414 files)
- .bidsignore
- .git
- .gitignore
- .nemar
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16
- sub-17

## dataset_description.json
```
{
  "Name": "Dataset of NIRS+EEG recordings from healthy subjects performing hand movements and receiving tactile stimulation with mirror",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "unknown",
  "Authors": [
    "n/a"
  ],
  "ReferencesAndLinks": [
    "https://www.nitrc.org/frs/?group_id=1748"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "7c18783a3b",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "URL": "https://www.nitrc.org/frs/?group_id=1748"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-05
sub-06
sub-07
sub-08
sub-09
sub-10
sub-11
sub-12
sub-13
sub-14
sub-15
sub-16
sub-17
sub-18
sub-19
sub-20
sub-21
sub-22
sub-23
sub-24
sub-25
sub-26
sub-27
sub-28
sub-29
sub-30

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Dataset of NIRS+EEG recordings from healthy subjects performing hand movements and receiving tactile stimulation with mirror

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

NITRC: Dataset of NIRS+EEG recordings from healthy subjects performing hand movements and receiving tactile stimulation with mirror: Tool/Resource Filelist # We are performing site maintenance. Some features may not not be available at this time. Below is a list of all files for Dataset of NIRS+EEG [...]

## Source

- Repository: other (:nitrc:1748)
- URL: https://www.nitrc.org/frs/?group_id=1748
- Licence stated by the source: unknown (no licence stated; private copy, not for redistribution)

## Contents of this copy

- Recordings converted: 87 of 87 selected (table files in the release); subjects: 29; total duration: 7.062 h.
- fNIRS recording files found by the census, by format: {'table': 87}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 90, 'm': 13, 'asv': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): 2h, move, stim.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 4872}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 29 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.

## Conversion

- signal tables were written to SNIRF 1.1. Raw light-intensity columns became CW amplitude channels (SNIRF dataType 1, one channel per source-detector pair and wavelength); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- MATLAB struct fNIRS per file (data.zip!Subject<k>_<condition>.mat): wl1 / wl2 (time x 28 raw intensity), time vector fNIRS.time, fNIRS.samplerate (5-6 Hz, per file), montage.chan_lab (28 10-5 labels), motion_marker.<start,fist,palm,table,end> (2h/move) or <start,end,sharp_*,soft_*> (stim) sample indices. wl1 = 760 nm and wl2 = 850 nm from the release's Code.zip CalculateWlToHb_3.m: "dpf1=6.2966; %DPF for 760 nm", "dpf2=5.23433; %DPF for 850 nm"; ReadSegments.m requires 'wl1', 'wl2', 'samplerate', 'motion_marker' and validates samplerate positive.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 87 of 87 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: channel labels in the source (fNIRS.montage.chan_lab, channel order): c5h, fcc3, ccp3, c3h, ccp1, fcc1, c1h, fccz, fc1h, ccpz, c2h, ccp2, cp2h, fcc2, c4h, fcc4, ccp4, c6h, cp1h, cppz, p1h, p2h, ppoz, fc2h, ffcz, f2h, f1h, affz; signal arrays without a probe layout: source/detector indices are the channel numbers; time from fNIRS.time.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 8967 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.

## Known gaps

- no associated paper identified.
- no licence stated by the source.
- files without fNIRS (fNIRS.samplerate == 0; make_nirs_figures.m: "if ~isfield(data, 'fNIRS') || data.fNIRS.samplerate == 0" skips them; 'create_files also produces EEG-only files') are not converted (Subject4).
- the channel -> source/detector pairing is not listed; the source has 2-D layout positions (montage src_pos/det_pos/chan_pos) and 10-5 labels (10 sources, 10 detectors, 28 channels) that are not converted: source/detector indices are the channel numbers 1-28.
- motion_marker values are MATLAB (1-based) sample indices; onset = fNIRS.time at index-1, relative to the first sample (checked against the simultaneous EEG.motion_marker times).
- fNIRS.evt_sample (trigger sample list), the EEG struct (21 ch, 250 Hz) and the accelerometer (fNIRS.acc) are not converted; signal unit not stated -> n/a.


```
## sample sub-01/nirs/sub-01_task-2h_nirs.json
```
{
  "TaskName": "2h",
  "SamplingFrequency": 4.99436,
  "NIRSChannelCount": 56,
  "NIRSSourceOptodeCount": 28,
  "NIRSDetectorOptodeCount": 28,
  "RecordingDuration": 274.31,
  "RecordingType": "continuous"
}

```
## sample sub-01/nirs/sub-01_task-2h_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S2_D2 760	NIRSCWAMPLITUDE	S2	D2	760.0	n/a	good
S2_D2 850	NIRSCWAMPLITUDE	S2	D2	850.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S3_D3 850	NIRSCWAMPLITUDE	S3	D3	850.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S5_D5 850	NIRSCWAMPLITUDE	S5	D5	850.0	n/a	good
S6_D6 760	NIRSCWAMPLITUDE	S6	D6	760.0	n/a	good
S6_D6 850	NIRSCWAMPLITUDE	S6	D6	850.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S7_D7 850	NIRSCWAMPLITUDE	S7	D7	850.0	n/a	good
S8_D8 760	NIRSCWAMPLITUDE	S8	D8	760.0	n/a	good
S8_D8 850	NIRSCWAMPLITUDE	S8	D8	850.0	n/a	good
S9_D9 760	NIRSCWAMPLITUDE	S9	D9	760.0	n/a	good
S9_D9 850	NIRSCWAMPLITUDE	S9	D9	850.0	n/a	good
S10_D10 760	NIRSCWAMPLITUDE	S10	D10	760.0	n/a	good
S10_D10 850	NIRSCWAMPLITUDE	S10	D10	850.0	n/a	good
S11_D11 760	NIRSCWAMPLITUDE	S11	D11	760.0	n/a	good
S11_D11 850	NIRSCWAMPLITUDE	S11	D11	850.0	n/a	good
S12_D12 760	NIRSCWAMPLITUDE	S12	D12	760.0	n/a	good
S12_D12 850	NIRSCWAMPLITUDE	S12	D12	850.0	n/a	good
S13_D13 760	NIRSCWAMPLITUDE	S13	D13	760.0	n/a	good
S13_D13 850	NIRSCWAMPLITUDE	S13	D13	850.0	n/a	good
S14_D14 760	NIRSCWAMPLITUDE	S14	D14	760.0	n/a	good
S14_D14 850	NIRSCWAMPLITUDE	S14	D14	850.0	n/a	good
S15_D15 760	NIRSCWAMPLITUDE	S15	D15	760.0	n/a	good
S15_D15 850	NIRSCWAMPLITUDE	S15	D15
```
## sample sub-01/nirs/sub-01_task-2h_events.tsv
```
onset	duration	trial_type	value
13.81558943	n/a	start	1.0
14.2160413	n/a	fist	1.0
15.21717096	n/a	palm	1.0
16.0180747	n/a	table	1.0
17.2194303	n/a	end	1.0
27.23072699	n/a	start	1.0
27.63117886	n/a	fist	1.0
28.83253446	n/a	palm	1.0
29.43321226	n/a	table	1.0
30.8347938	n/a	end	1.0
39.44450895	n/a	start	1.0
40.04518675	n/a	fist	1.0
41.04631642	n/a	palm	1.0
41.84722015	n/a	table	1.0
43.44902762	n/a	end	1.0
51.45806497	n/a	start	1.0
52.45919464	n/a	fist	1.0
53.46032431	n/a	palm	1.0
54.06100211	n/a	table	1.0
55.66280958	n/a	end	1.0
65.07342847	n/a	start	1.0
65.67410627	n/a	fist	1.0
66.87546187	n/a	palm	1.0
67.47613967	n/a	table	1.0
69.07794714	n/a	end	1.0
76.48630669	n/a	start	1.0
76.88675856	n/a	fist	1.0
78.08811416	n/a	palm	1.0
78.68879196	n/a	table	1.0
80.0903735	n/a	end	1.0
88.29963678	n/a	start	1.0
88.70008865	n/a	fist	1.0
90.30189612	n/a	palm	1.0
90.90257392	n/a	table	1.0
92.70460732	n/a	end	1.0
99.1118372	n/a	start	1.0
99.71251501	n/a	fist	1.0
100.7136447	n/a	palm	1.0
101.5145484	n/a	table	1.0
103.1163559	n/a	end	1.0
111.3256192	n/a	start	1.0
112.1265229	n/a	fist	1.0
112.9274266	n/a	palm	1.0
113.7283304	n/a	table	1.0
115.5303638	n/a	end	1.0
123.3391752	n/a	start	1.0
123.939853	n/a	fist	1.0
125.1412086	n/a	palm	1.0
125.5416605	n/a	table	1.0
127.3436939	n/a	end	1.0
135.5529571	n/a	start	1.0
135.953409	n/a	fist	1.0
137.5552165	n/a	palm	1.0
138.1558943	n/a	table	1.0
139.5574758	n/a	end	1.0
147.3662872	n/a	start	1.0
147.7667391	n/a	fist	1.0
149.1683206	n/a	palm	1.0
149.9692244	n/
```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
S13	source	n/a	n/a	n/a	n/a	n/a	n/a
S14	source	n/a	n/a	n/a	n/a	n/a	n/a
S15	source	n/a	n/a	n/a	n/a	n/a	n/a
S16	source	n/a	n/a	n/a	n/a	n/a	n/a
S17	source	n/a	n/a	n/a	n/a	n/a	n/a
S18	source	n/a	n/a	n/a	n/a	n/a	n/a
S19	source	n/a	n/a	n/a	n/a	n/a	n/a
S20	source	n/a	n/a	n/a	n/a	n/a	n/a
S21	source	n/a	n/a	n/a	n/a	n/a	n/a
S22	source	n/a	n/a	n/a	n/a	n/a	n/a
S23	source	n/a	n/a	n/a	n/a	n/a	n/a
S24	source	n/a	n/a	n/a	n/a	n/a	n/a
S25	source	n/a	n/a	n/a	n/a	n/a	n/a
S26	source	n/a	n/a	n/a	n/a	n/a	n/a
S27	source	n/a	n/a	n/a	n/a	n/a	n/a
S28	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a
D4	detector	n/a	n/a	n/a	n/a	n/a	n/a
D5	detector	n/a	n/a	n/a	n/a	n/a	n/a
D6	detector	n/a	n/a	n/a	n/a	n/a	n/a
D7	detector	n/a	n/a	n/a	n/a	n/a	n/a
D8	detector	n/a	n/a	n/a	n/a	n/a	n/a
D9	detector	n/a	n/a	n/a	n/a	n/a	n/a
D10	detector	n/a	n/a	n/a	n/a	n/a	n/a
D11	detector	n/a	n/a	n/a	n/a	n/a	n/a
D12	detector	n/a	n/a	n/a	n/a	n/a	n/a
D13	detector	n/a	n/a	n/a	n/a	n/a	n/a
D14	dete
```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
