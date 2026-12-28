[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001954-blue)](https://doi.org/10.82901/nemar.nm001954)

# L-FAME: Longitudinal Focused Attention Meditation EEG Dataset and Benchmark

Raw 64-channel scalp EEG from 74 healthy adults, recorded before and after six weeks of focused attention meditation training. All 74 participants have a pre-training recording and 44 returned for a post-training recording, giving 118 continuous recordings (59.49 hours). The accompanying EEGLAB derivatives cover 4 of 74 participants.

## Source

- Dataset: https://huggingface.co/datasets/L-FAME-Dataset-Benchmark/L-FAME (revision `09d836c4417025c55e9c7d382d600357516ba997`)
- Paper: Li A., Syed A.B.R., Alzweri H., Liu T., Cohen B.H., Ravishankar S. (2026). L-FAME: Longitudinal Focused Attention Meditation EEG Dataset and Benchmark. https://doi.org/10.48550/arXiv.2605.22893
- Benchmark code by the authors: https://github.com/Angqi-Li/L-FAME-Benchmark

## License

CC BY-NC 4.0, as stated by the source dataset. The full text is in `LICENSE`. The authors require attribution and noncommercial use. Their dataset card also requires users to refrain from re-identification and comply with applicable data protection laws.

## Ethics

The [dataset card](https://huggingface.co/datasets/L-FAME-Dataset-Benchmark/L-FAME/blob/09d836c4417025c55e9c7d382d600357516ba997/README.md#ethics-statement) and the paper report the same approval and consent statement.

> "All experimental procedures were approved by the Institutional Review Board (IRB) of Michigan State University. All participants provided written informed consent prior to the commencement of the study."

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

Each session is one continuous recording, `task-meditation`, with five blocks in a fixed order. The 118 event tables contain 589 block onsets. The `sample` column counts from zero, so it is one less than the corresponding BrainVision marker position.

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

- Raw data: all 118 BrainVision recordings and their BIDS sidecars from the pinned revision. Signal samples are unchanged. The channel quality flags differ as described below.
- `derivatives/eeglab_preproc`: 39 pre-ICA `.set` files with 39 companion `.fdt` files and 23 post-ICA `.set` files with embedded samples. All have 65 channels at 250 Hz, including FCz in the common average. The authors applied a 1 Hz high-pass filter, Zapline-plus line-noise removal, artifact subspace reconstruction and common-average referencing. Files named `preica` precede ICA component removal and files named `icrm` follow it. The derivative folders use the same two-digit participant labels as the raw data. The original filenames retain the authors’ three-digit padding because each pre-ICA header refers to its companion file by name. The converted files replace a local folder path with a neutral placeholder and omit the MATLAB file creation timestamps. The signal samples are unchanged.
- `derivatives/neuralreport`: an automated check of recording durations, sampling rates and channels. It includes no evoked, encoding or decoding analysis.
- `dataset_api.py` and `croissant.json`: the authors' loader and metadata, unchanged. The loader reads the NumPy tensors (`.npy`) from a local folder, and those tensors are not in this repository.

The EEGLAB subset includes all available files for three participants and part of a fourth. For the fourth, the baseline silent meditation block lacks both processing stages here. The source revision provides the pre-ICA pair and post-ICA file for that block. Across the full cohort, 707 `.set` and 261 `.fdt` files remain upstream, including all EEGLAB files for 70 participants. These omissions affect only the derivative subset. The raw recordings cover all 74 participants.

The two NumPy collections (1,178 arrays), ASR summary (`preprocessing_asr_summary.csv`), questionnaire workbook, study design image and additional Python loader (`lfame.py`) remain at the source.

## Known data limitations

- `sub-43`, `ses-posmedita`: no `restOE` marker, so four blocks are annotated.
- The last block (`slMedita`) ends with the recording before its planned 480 s in `sub-36`, `ses-posmedita` (441.7 s) and `sub-63`, `ses-premedita` (479.4 s).
- Ten channels have a constant value across every sample of a recording. The corresponding `*_channels.tsv` files mark them as `bad` here. The source labels them `good`. The affected channels are C4 in `sub-21`, `ses-posmedita`; C4 in `sub-48`, `ses-premedita`; and P4, O1, O2, PO3, PO4, PO8, PO9 and PO10 in `sub-46`, `ses-posmedita`.
