VERIFY: RESOLVED
P1-1 RESOLVED ./fnirs-bids-20261104/code/7c18783a3b/scripts/fnirs_bids/configs/nitrc_1748.json all 9 arrays.events entries have index_base 1 (readers_extra.py:109 subtracts it); ./fnirs-bids-20261104/work/nitrc_1748/bids/sub-10/nirs/sub-10_task-2h_events.tsv first start onset 14.030 s (review: base-1 / EEG-aligned value about 14.03 s; old base-0 value was 14.230 s); README line 52 now says 1-based indices.
P1-2 RESOLVED config adds fist, palm, table entries; events.tsv over the tree now contain fist 1125, palm 1125, table 1125 (plus start/end 1682, sharp_*/soft_* 557 each); sub-10 task-2h has 95 events (was 38 = start + end only). Gate events 8967 = 8967.

Gate: ./fnirs-bids-20261104/work/nitrc_1748/STATE last line gated_ok (09:25:30Z); converter_commit 7c18783a3b; conv/gate_report.json verdict GATE_OK, validator 0 errors, roundtrip 87/87 exact/mne_ok, subjects 29.
Note: P2-3 still applies (the event gate uses the same config entries, so it confirms counts, not the mapping); the onset check above is an independent comparison against the review's EEG-alignment value. P2-1 description override and P2-2 coordsystem text remain NEEDS_CODE. No new P0 noticed.
