# L-FAME: Longitudinal Focused Attention Meditation EEG Benchmark

Raw 64-channel scalp EEG from 74 healthy adults, recorded before and after six weeks of focused attention meditation training. All 74 participants have a pre-training recording and 44 returned for a post-training recording, giving 118 continuous recordings (59.5 hours).

## Source

- Dataset: https://huggingface.co/datasets/L-FAME-Dataset-Benchmark/L-FAME (revision `09d836c4417025c55e9c7d382d600357516ba997`)
- Paper: Li A., Syed A.B.R., Alzweri H., Liu T., Cohen B.H., Ravishankar S. (2026). L-FAME: Longitudinal Focused Attention Meditation EEG Dataset and Benchmark. https://doi.org/10.48550/arXiv.2605.22893
- Benchmark code by the authors: https://github.com/Angqi-Li/L-FAME-Benchmark

## License

CC BY-NC 4.0, as stated by the source dataset. The full text is in `LICENSE`.

## Ethics

The authors state: "All experimental procedures were approved by the Institutional Review Board (IRB) of Michigan State University. All participants provided written informed consent prior to the commencement of the study."

## Participants

`participants.tsv` gives group, session completion, age, sex and handedness.

| Group | Practice | Pre-training | Post-training |
|---|---|---|---|
| BF | Breath focus | 16 | 9 |
| HK | Hare Krishna mantra | 31 | 19 |
| SA | SA-TA-NA-MA mantra | 27 | 16 |
| Total | | 74 | 44 |

There are 46 female and 28 male participants. Handedness is missing for one participant.

## Sessions and task

- `ses-premedita`: baseline recording before the training period.
- `ses-posmedita`: follow-up recording after six weeks of home practice.

Each session is one continuous recording, `task-meditation`, with five blocks in a fixed order. Block onsets are in `*_events.tsv`.

| Order | `trial_type` | `value` | Planned duration | Condition |
|---|---|---|---|---|
| 1 | `restOE` | 4 | 120 s | Eyes-open rest |
| 2 | `restCE01` | 2 | 240 s | Eyes-closed rest, mind wandering |
| 3 | `Medita` | 1 | 480 s | Active meditation, group-specific |
| 4 | `restCE02` | 3 | 240 s | Eyes-closed rest |
| 5 | `slMedita` | 5 | 480 s | Silent meditation, group-specific, eyes closed |

The experimenter marked each block onset with a keyboard marker after giving the instruction. Periods between blocks are not annotated.

## Recording setup

- Amplifier: mBrainTrain Smarting PRO X, with a 64-channel EASYCAP cap
- Sampling rate: 250 Hz; reference FCz; ground Fpz; power line 60 Hz
- Electrode positions are template positions (MNE `standard_1005`), not individually digitised

## What is included

- Raw data: every BrainVision recording and BIDS sidecar in the source revision, copied without changes to the signals.
- `derivatives/eeglab_preproc`: the authors' EEGLAB files for 4 of the 74 participants only. This is preprocessed data: 1 Hz high-pass, Zapline-plus line-noise removal, artifact subspace reconstruction, and common-average reference. Files named `preica` precede ICA component removal and files named `icrm` follow it. Participant labels have three digits here and two digits in the raw data, so `sub-001` is `sub-01`. A local folder path stored in the `.set` files was replaced with a neutral placeholder; signals and all other fields are unchanged.
- `derivatives/neuralreport`: an automated check of recording durations, sampling rates and channels. It includes no evoked, encoding or decoding analysis.
- `dataset_api.py` and `croissant.json`: the authors' loader and metadata, unchanged. Both describe the complete source release. The loader reads the NumPy tensors (`.npy`) from a local folder, and those tensors are not in this repository.

Not included: the EEGLAB files for the other 70 participants, both NumPy tensor tiers, and the questionnaire workbook (PSS, FFMQ-SF, MAIA-2). They are available from the source dataset.

## Known data limitations

- `sub-43`, `ses-posmedita`: no `restOE` marker, so four blocks are annotated.
- The last block (`slMedita`) ends with the recording before its planned 480 s in `sub-36`, `ses-posmedita` (441.7 s) and `sub-63`, `ses-premedita` (479.4 s).
- Some channels are constant for the whole recording although `*_channels.tsv` marks them `good`, as in the source: C4 in `sub-21`, `ses-posmedita`; C4 in `sub-48`, `ses-premedita`; and P4, O1, O2, PO3, PO4, PO8, PO9 and PO10 in `sub-46`, `ses-posmedita`.
