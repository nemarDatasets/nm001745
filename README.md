[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001745-blue)](https://doi.org/10.82901/nemar.nm001745)

# Regulation of Brain Cognitive States through Auditory, Gustatory, and Olfactory Stimulation with Wearable Monitoring

**Source:** https://physionet.org/content/brain-wearable-monitoring/1.0.0/
**DOI:** 10.13026/jr6f-wc85
**License:** ODC-By-1.0

## Overview

This BIDS dataset contains wearable EEG recordings from 20 healthy adult participants
who performed an auditory n-back cognitive task under four sensory stimulation conditions:
no music, relaxing music, stressful music, and new music. EEG was recorded using a Muse
wearable headset (Interaxon Inc.) while participants underwent auditory, gustatory, and
olfactory stimulation.

The dataset is organized in two independent experiments:
- Experiment 1: subjects sub-exp1s01 through sub-exp1s10 (original IDs: A1-A10)
- Experiment 2: subjects sub-exp2s01 through sub-exp2s10 (original IDs: B1-B10)

## Conversion scope

All 20 EEG recordings from PhysioNet version 1.0.0 were converted to BIDS.
Approximately 6.2 h of EEG recorded across 20 participants.

Included files per subject: EEG data (5 channels: TP9, AF7, AF8, TP10, Right AUX at 256 Hz)
in BrainVision format, and events from Muse app tag markers where available.
Detailed behavioral responses (n_back_responses.csv) are not included in this BIDS conversion
but are available in the original PhysioNet deposit.

## Channels

| Name | Type | Description |
|------|------|-------------|
| TP9  | EEG  | Left temporal-parietal |
| AF7  | EEG  | Left anterior frontal |
| AF8  | EEG  | Right anterior frontal |
| TP10 | EEG  | Right temporal-parietal |
| RightAUX | MISC | Right auxiliary channel |

Muse standard montage, single reference per electrode, no explicit ground channel.

## Task

Task name: `nback`

Participants performed an auditory n-back task (1-back and 2-back blocks) while listening
to different types of music (or no music). The n-back task required participants to monitor
auditory stimuli and respond when the current stimulus matched the one presented n trials
prior. See n_back_responses.csv in the original PhysioNet deposit for trial-level responses.

## Events

Events files (where present) contain timestamps from Muse app tags that mark experiment
block boundaries within the EEG recording window. Only tags within the EEG recording
duration are included.

## Ethics

All the experimental procedures and corresponding documents were approved by the institutional review board at the University of Houston, TX, USA (STUDY 00002490).

## Citation

Fekri Azgomi H, Branco L, Amin MR, Khazaei S, Faghih RT (2021). Regulation of Brain Cognitive States through Auditory, Gustatory, and Olfactory Stimulation with Wearable Monitoring.
PhysioNet. https://doi.org/10.13026/jr6f-wc85
