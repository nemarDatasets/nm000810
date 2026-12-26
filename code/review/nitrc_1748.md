VERDICT: FIX

# QA review: nitrc_1748 (lane 7, rv_02, 2026-11-05)

## Summary
The arrays reader converted MATLAB `fNIRS` structs to SNIRF: 87 files, 29 subjects (one participant is EEG-only and skipped), wl1/wl2 = 760/850 nm raw
intensity, per-file time vector. The signal path is exact. Two P1 event errors are fixable in the config:
(1) motion_marker indices are 1-based (MATLAB), but they were read 0-based, so every onset is one sample (about 0.2 s) late;
(2) the 2h/move files carry `fist`, `palm` and `table` markers that are not converted. The gate counts events with the same config, so it cannot
detect either error. Metadata (Name, README description) contains scraped web-page text.

## Findings

### P1-1 Event onsets one sample late (index_base 0 used for MATLAB 1-based sample indices)
- Evidence: config `arrays.events[*].index_base: 0`. In every checked file (22 files, every 4th of 87), the fNIRS motion_marker.start
  times are compared with the simultaneous EEG.motion_marker.start times (EEG at 250 Hz). With base 1, the median |fNIRS - EEG| is 0.048-0.089 s (within half a
  fNIRS sample, as quantisation predicts). With base 0, it is 0.171-0.254 s (about one sample off). In addition, `fNIRS.evt_sample` starts at 1
  (e.g. Subject10_2h: [1, 70, 132, ...]), which is MATLAB indexing. Example: sub-10 task-2h first `start` onset 14.230 s. EEG gives about
  13.98 s relative to its own first sample, and base 1 gives 14.03 s.
- Fix (config): `"index_base": 1` for every event entry. Update the known_gaps text, which now says "taken 0-based".

### P1-2 fist / palm / table markers dropped in 58 of 87 files
- Evidence: motion_marker field sets over all 87 fNIRS files: 2h (29), lh_move (17), rh_move (12) have {start, fist, palm, table, end}.
  lh_stim (17) and rh_stim (12) have {start, sharp_start, sharp_end, soft_start, soft_end, end}. The config lists only start/end/sharp_*/soft_*,
  so the movement-phase markers of the 2h/move runs are missing (sub-10 task-2h has 38 events = start + end only).
- Fix (config): add `fist`, `palm`, `table` event entries (mode samples, index_base 1, optional true).

### P2-1 Name and README description are scraped NITRC page text
- Evidence: dataset_description Name ends with ": Tool/Resource Filelist" and starts with "NITRC: ". README "Original description" contains
  "We are performing site maintenance. Some features may not not be available at this time. Below is a list of all files ...". Authors is ["n/a"].
- Fix: config `"name": "Dataset of NIRS+EEG recordings from healthy subjects performing hand movements and receiving tactile stimulation with mirror"`.
  NEEDS_CODE for a description override (no config key for the description). Add authors only from a verified source; leave n/a until then.

### P2-2 coordsystem.json says the source stores no optode positions
- Evidence: fNIRS.montage has src_pos/det_pos/chan_pos (2-D) and src_lab/det_lab (10 each, 10-5 names) plus chan_lab (28). coordsystem.json for every
  subject says "The source file stores no optode positions". README "Optode positions" says the files "carry no optode positions".
- Fix: NEEDS_CODE (coordsystem text when positions exist but are not used). Possibly also derive the channel -> source/detector pairing from the
  chan_pos midpoints and write the 2-D layout. Until then, known_gaps should say that 2-D layout positions and labels exist in the source.

### P2-3 Gates cannot detect event mapping errors for this dataset
- Evidence: gate "src_stim_rows" equals the reader's own event count from the same config entries, so missing fields (P1-2) and the index base (P1-1)
  pass silently.
- Fix: NEEDS_CODE. For arrays readers, the event check should enumerate all motion_marker fields in the source and report the unconverted ones.

### P3-1 fNIRS.evt_sample and fNIRS.acc not listed or converted
- Evidence: evt_sample (the EEG/fNIRS trigger sample list) is not in events and not in known_gaps. acc is listed.
- Fix: add evt_sample to known_gaps, or convert it as `trigger` events (index_base 1).

## Checks performed
- Read packet, l7/tables/nitrc_1748.md, config (snapshot fc98802212), conversion_report record fields, gate/privacy json, code/summary.json.
- Source data.zip: all .mat fNIRS structs, with motion_marker field census per condition and the EEG/fNIRS onset alignment test (22 files). Subject10_2h: time[0]
  = -0.559 s; onsets in events.tsv are relative to time[0], as the converter intends.
- BIDS: events sample, sidecars, one SNIRF metaDataTags (MeasurementDate unknown). privacy 0 findings. No ISO dates in json/tsv/README.
- Task/acq: task from condition (2h/move/stim), acq = hand (lh/rh). This is acceptable, though hand could also be a task entity variant.

## Not covered
- Whether `end` marks movement end or the trial end. The 1-based conclusion rests on the EEG alignment and evt_sample, not on documentation.
- The licence was not re-checked on NITRC (stated unknown).

## PROPOSED_CONFIG
```json
{
 "reader": "arrays",
 "census_why_regex": "fNIRS\\.wl1",
 "include_regex": "data\\.zip!Subject\\d+_[A-Za-z0-9_]+\\.mat$",
 "subject_regex": "Subject(\\d+)_",
 "task_regex": "Subject\\d+_(?:[lr]h_)?(2h|move|stim)\\.mat$",
 "acq_regex": "Subject\\d+_([lr]h)_",
 "name": "Dataset of NIRS+EEG recordings from healthy subjects performing hand movements and receiving tactile stimulation with mirror",
 "arrays": {
  "container": "mat",
  "signals": [
   {"var": "fNIRS.wl1", "kind": "raw:760"},
   {"var": "fNIRS.wl2", "kind": "raw:850"}
  ],
  "time_var": "fNIRS.time",
  "skip_if_zero_var": "fNIRS.samplerate",
  "labels_var": "fNIRS.montage.chan_lab",
  "events": [
   {"var": "fNIRS.motion_marker.start", "mode": "samples", "name": "start", "index_base": 1, "optional": true},
   {"var": "fNIRS.motion_marker.fist", "mode": "samples", "name": "fist", "index_base": 1, "optional": true},
   {"var": "fNIRS.motion_marker.palm", "mode": "samples", "name": "palm", "index_base": 1, "optional": true},
   {"var": "fNIRS.motion_marker.table", "mode": "samples", "name": "table", "index_base": 1, "optional": true},
   {"var": "fNIRS.motion_marker.end", "mode": "samples", "name": "end", "index_base": 1, "optional": true},
   {"var": "fNIRS.motion_marker.sharp_start", "mode": "samples", "name": "sharp_start", "index_base": 1, "optional": true},
   {"var": "fNIRS.motion_marker.sharp_end", "mode": "samples", "name": "sharp_end", "index_base": 1, "optional": true},
   {"var": "fNIRS.motion_marker.soft_start", "mode": "samples", "name": "soft_start", "index_base": 1, "optional": true},
   {"var": "fNIRS.motion_marker.soft_end", "mode": "samples", "name": "soft_end", "index_base": 1, "optional": true}
  ]
 },
 "table_note": "MATLAB struct fNIRS per file (data.zip!Subject<k>_<condition>.mat): wl1 / wl2 (time x 28 raw intensity), time vector fNIRS.time, fNIRS.samplerate (5-6 Hz, per file), montage.chan_lab (28 10-5 labels), motion_marker.<start,fist,palm,table,end> (2h/move) or <start,end,sharp_*,soft_*> (stim) sample indices. wl1 = 760 nm and wl2 = 850 nm from the release's Code.zip CalculateWlToHb_3.m: \"dpf1=6.2966; %DPF for 760 nm\", \"dpf2=5.23433; %DPF for 850 nm\"; ReadSegments.m requires 'wl1', 'wl2', 'samplerate', 'motion_marker' and validates samplerate positive.",
 "known_gaps": [
  "files without fNIRS (fNIRS.samplerate == 0; make_nirs_figures.m: \"if ~isfield(data, 'fNIRS') || data.fNIRS.samplerate == 0\" skips them; 'create_files also produces EEG-only files') are not converted (one participant)",
  "the channel -> source/detector pairing is not listed; the source has 2-D layout positions (montage src_pos/det_pos/chan_pos) and 10-5 labels (10 sources, 10 detectors, 28 channels) that are not converted: source/detector indices are the channel numbers 1-28",
  "motion_marker values are MATLAB (1-based) sample indices; onset = fNIRS.time at index-1, relative to the first sample (checked against the simultaneous EEG.motion_marker times)",
  "fNIRS.evt_sample (trigger sample list), the EEG struct (21 ch, 250 Hz) and the accelerometer (fNIRS.acc) are not converted; signal unit not stated -> n/a"
 ]
}
```
