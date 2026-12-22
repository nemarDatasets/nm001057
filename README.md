# Verbal Episodic Processing in Newborns. — MVM Study with newborns - Research Data Unipd

Experiment testing newborns' verbal memory when an interfering word acoustically different from the familiarization word is presented during the retention period.
Infants were tested while sleeping.

The protocol included
 
(1) First part:
- 5 blocks of familiarisation with a 2-syllable word (X) uttered by a female speaker (f1)
- 5 blocks of interference with a different 2-syllable word (y) uttered by a female speaker (m1)
- 5 blocks of test with either the word X or a new 2-syllable word (Z) uttered by a female speaker (f1)

(2) 9 minutes of silence. 

(3) Second part: 
It had the same structure as the first part, but for infants that heard the same word (XyX), a new one was presented (XyZ), and for infants that heard a different word (XyZ), the same was presented (XyX)
The words and the voices of the first part were different from the second part

Group A: Part 1 = XyX, Part 2 = XyZ
Group B: Part 1 = XyZ, Part 2 = XyX

## This deposit

- This deposit contains fNIRS recordings in SNIRF format: 45 newborns, 1 session per participant (no `ses-*` subfolder), 45 recordings (`sub-<label>/nirs/sub-<label>_task-mvm3_run-01_nirs.snirf`), with `channels.tsv`, `optodes.tsv`, `coordsystem.json`, and `_nirs.json` sidecars. Each SNIRF file holds 84 channels (42 source-detector channels x 2 wavelengths, raw continuous-wave amplitude, SNIRF dataType 1) from 16 sources and 15 detectors, sampled at 7.63 Hz (`7.6293919484280295` Hz or `7.629405826231685` Hz in sidecars).
- Acquisition (paper, doi:10.7554/eLife.109096): NIRx NIRSport, light sources of 760 and 850 nm, 16 sources and 15 detectors forming 42 channels, positioned on the 10-20 system over the inferior frontal gyrus, superior temporal gyrus and parietal lobes; mean source-detector distance 2.13 cm; 7.63 Hz. Newborns were tested asleep. `optodes.tsv` gives standard 10-20 template coordinates (EasyCap/NIRx montage, mm) in the template columns, not positions measured on the infants.
- Cohort & clinical-variable public sharing scope (`participants.tsv`): 45 newborns, 22 female and 23 male, aged 0-4 days; gestational age 37.00-41.14 weeks (44 given); birth weight 2400-4180 g (43 given); birth length 46-53 cm; head circumference 31.5-36 cm; delivery mode (`N` / `CS`), APGAR scores (`APGAR1`, `APGAR2`, `AGGAR10`), and home languages. The paper reports newborns recruited at the University Hospital of Padova between May and September 2023, 32 of them analysed (18 female) and 11 excluded; the release does not say which of its 45 recordings the paper analysed. All per-infant clinical variables in `participants.tsv` are paired only with anonymized subject IDs (no names, exact birth dates, or hospital record numbers) and match the data intentionally made public by the original authors under CC BY 4.0 in Research Data Unipd item 1403 (`doi:10.25430/researchdata.cab.unipd.it.00001403`).
- Source release: Research Data Unipd, MVM Study with newborns, doi:10.25430/researchdata.cab.unipd.it.00001403 (item 1403, deposited 23 October 2024; files MVM_DATA-bids_NEW.zip and README.txt; CC BY 4.0). A newer version of the item was deposited on 28 May 2025; this deposit cites item 1403. The protocol text above is the release README.

## Directory layout

- `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `.bidsignore`, `participants.tsv`, `participants.json`
- `sub-<label>/nirs/`: `sub-<label>_coordsystem.json`, `sub-<label>_optodes.json`, `sub-<label>_optodes.tsv`, `sub-<label>_task-mvm3_run-01_channels.json`, `sub-<label>_task-mvm3_run-01_channels.tsv`, `sub-<label>_task-mvm3_run-01_nirs.json`, `sub-<label>_task-mvm3_run-01_nirs.snirf` (45 subjects, 45 recordings)

## Citation and contact

Silvia Benavides-Varela. "Verbal Episodic Processing in Newborns. — MVM Study with newborns - Research Data Unipd". https://researchdata.cab.unipd.it/1403/. This deposit is a BIDS conversion of that release.

## Conversion

- Source files from Research Data Unipd item 1403 (doi:10.25430/researchdata.cab.unipd.it.00001403, MVM_DATA-bids_NEW.zip) were packaged into this BIDS-NIRS (BIDS 1.10) release without altering the 45 SNIRF signal files (84 channels = 42 source-detector pairs x 2 wavelengths at 7.63 Hz; all 45 headers carry only a uniform export MeasurementDate 2024-10-01 rather than individual birth or session dates).
- Accompanying BIDS sidecars (`_nirs.json`, `_channels.tsv`, `_optodes.tsv`, `_coordsystem.json`, `participants.tsv`, `participants.json`) preserve cohort and acquisition metadata under CC-BY-4.0.

## Licence and ethics status

- Licence recorded for this deposit: CC-BY-4.0 (official `LICENSE` file at dataset root), matching the CC-BY-4.0 licence of the Research Data Unipd source release (doi:10.25430/researchdata.cab.unipd.it.00001403).
- Ethics approvals recorded in `dataset_description.json`: The Ethics Committee for Clinical Research of the Province of Padova, Italy, approved the study (eLife 2025, doi:10.7554/eLife.109096, PMC13293605).

## At a glance

- 45 participant(s); 45 SNIRF recording(s); 84 channels per recording; task(s): mvm3; device (sidecar): NIRx NIRSport; sampling 7.63 Hz (details in Conversion above).
