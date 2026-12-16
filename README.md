[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001191-blue)](https://doi.org/10.82901/nemar.nm001191)

# Replication Data for: An auditory brain-computer interface based on selective attention to multiple tone streams

## What this dataset is

BIDS (raw) EEG dataset: Replication Data for: An auditory brain-computer interface based on selective attention to multiple tone streams. This deposit contains 11 participant(s); 66 EEG recording(s); task(s): high, low, mid. Source record: https://dataverse.harvard.edu/citation?persistentId=doi:10.7910/DVN/MQOVEY.
An auditory ERP (Event-Related Potentials) paradigm based on auditory stream segregation for 3-class BCI application was investigated by EEG measurements. This dataset contains 64ch EEG (electroencephalography) and 2ch EOG (electrooculography) recorded data.

This BIDS dataset contains 66 recordings (66 BrainVision) from 11 subject labels, 5.8 h of data in total (measured from the file headers).


## Citation and contact

Kojima, Simon, Kanoh, Shin'ichiro. "Replication Data for: An auditory brain-computer interface based on selective attention to multiple tone streams". https://dataverse.harvard.edu/citation?persistentId=doi:10.7910/DVN/MQOVEY. This deposit is a BIDS-converted BIDS conversion of that release.

## Source
Upstream record: Replication Data for: An auditory brain-computer interface based on selective attention to multiple tone streams, https://doi.org/10.7910/DVN/MQOVEY (CC0-1.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1371/journal.pone.0303565
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 11 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in EDF, BDF, BrainVision or WFDB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- BrainVision files (header, marker and data file) are copied apart from file renaming and the references between the three files (anonymisation edits, if any were made, are listed below); the markers are also listed in `events.tsv`.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 8 .m file(s); 5 .py file(s); 1 .ced file(s); 1 .md file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars preserving the underlying signal values. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: This study protocol was approved by the Review Board on Bioengineering Research Ethics of Shibaura Institute of Technology and was conducted in accordance with the Declaration of Helsinki. (https://doi.org/10.1371/journal.pone.0303565).

## At a glance

- 11 participant(s); 66 EEG recording(s); task(s): high, low, mid; device (sidecar): Brain Products; sampling 1000.0 Hz (conversion is BIDS-converted; details in Conversion above).
