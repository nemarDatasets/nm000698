[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000698-blue)](https://doi.org/10.82901/nemar.nm000698)

# Mother-child pairs: mother data

In short: fNIRS of mothers from mother-child dyads in a delay-of-gratification study of young children (Zhao 2022).

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

3-year-old children's delay of gratification fNIRS


## Citation and contact

Zhao, Hui. "mother-child pairs_mother data". https://figshare.com/articles/dataset/mother-child_pairs_mother_data/19722649. This deposit is a BIDS-NIRS (SNIRF) conversion of that release.

## Source

- Repository: figshare (figshare:19722649)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.19722649.v1
- URL: https://figshare.com/articles/dataset/mother-child_pairs_mother_data/19722649
- Creators (repository metadata): Zhao, Hui
- Publication year: 2022
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)


## Licence

- Licence: CC-BY-4.0, as stated on the upstream record (DataCite rights of the exact version cited in Source); the same licence is in `License`, LICENSE and sourcedata/LICENCE-source.txt.

## At a glance

- 30 participant(s); 30 SNIRF recording(s); task(s): unknown; sampling 10.1725 Hz.

## Contents of this copy

- Recordings converted: 30 of 30 selected (nirs files in the release); subjects: 30; total duration: 7.742 h.
- fNIRS recording files found by the census, by format: {'nirs': 30}. Only the nirs files were converted.
- Tasks (BIDS task labels): unknown.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files: 88 `NIRSCWAMPLITUDE` channels per recording (44 source-detector pairs x 2 wavelengths; 2,640 total channel entries across all 30 recordings), sampled at `10.1725 Hz` (reported as `10.17 Hz` when rounded to two decimals). `channels.tsv` units are `n/a` unless the SNIRF file states a `dataUnit`.

## Participants

- participants.tsv lists the 30 converted subjects. The release has no per-subject demographic table, so only participant_id is given.

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: the source codes (F###, as in the source file names) are kept unchanged as BIDS labels.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 30 of 30 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (b) 3D positions, subject/unstated frame.

## Events

- 785 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.

## Known gaps

- No per-subject demographic table is included in the source release. The associated primary publication is Zhao et al. (2023), Cerebral Cortex 33(10):6063-6076 (https://doi.org/10.1093/cercor/bhac484).

## Source data

- sourcedata/figshare_19722649/: the original release files, unmodified (see sourcedata/README for origin, retrieval date, checksums, licence and the files left out by the privacy screen).

## Associated article

- Zhao et al. (2023), *Cerebral Cortex* 33(10):6063-6076, https://doi.org/10.1093/cercor/bhac484. Its data availability statement reads: "The data for this study are publicly accessible from figshare database (https://figshare.com/authors/Hui_Zhao/12504598)." This record's figshare author account is that page (author id 12504598). The article reports that "At the end, 30 mother–child pairs and 30 stranger–child pairs had valid data."
- The article's text was read on the publisher's page (https://academic.oup.com/cercor/article/33/10/6063/6958641) on 2026-12-05.
- Timestamps in the automated QC report (`derivatives/neuralreport/`), `sourcedata/` provenance records, and the article-access date above (2026-12-05) are processing or download/retrieval times, not recording or acquisition dates.

## Ethics

The Ethics statement of the associated article (Zhao et al., 2023, https://doi.org/10.1093/cercor/bhac484) reads, as printed (including "Review Broad"):

"Written informed consent was obtained from the mothers of the children and the unfamiliar adults. The study protocol was approved by the Institutional Review Broad of the State Key Laboratory of Cognitive Neuroscience and Learning at Beijing Normal University."

The same text is recorded in `EthicsApprovals`.

## Task Scope

The 30 fNIRS recordings in this mother subset are labeled `task-unknown` because the linked delay-of-gratification study (https://academic.oup.com/cercor/article/33/10/6063/6958641) does not establish which specific experimental blocks or conditions these files contain; `task-unknown` is retained rather than guessing.

## File Organization
- `dataset_description.json`, `participants.tsv`, `participants.json`, `task-unknown_events.json`, `CHANGES`, `README.md`, `LICENSE`: top-level BIDS metadata, event definitions, release notes, and official CC-BY-4.0 license.
- `sub-*/nirs/` (30 subjects, `sub-F014` through `sub-F091`): BIDS-NIRS recordings (SNIRF, 88 channels at 10.1725 Hz / 10.17 Hz rounded) with `*_nirs.json`, `*_channels.tsv`, `*_optodes.tsv`, `*_coordsystem.json`, and `*_events.tsv`.
- `sourcedata/`: original Figshare release files (`sourcedata/figshare_19722649/`), provenance (`sourcedata/README`, `sourcedata/LICENCE-source.txt`), and repository metadata plain text (`sourcedata/paper/10.6084_m9.figshare.19722649.v1.txt`, `sourcedata/paper/LICENSE.txt`).
- `derivatives/neuralreport/`: automated quality-control summary (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
