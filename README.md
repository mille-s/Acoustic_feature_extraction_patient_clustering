# Acoustic_linguistic_patient_clustering

This study looks for speaking profiles among patients, by clustering 200 recorded doctor–patient interviews. Each interview is described by three sources of features: acoustic features of the recording, LIWC-22 word categories (French dictionary) and morphosyntactic features computed with Profiling-UD from Stanza parses (French `combined` model); LIWC and UD are computed on the patient's turns only. An ablation study compares each source alone, the two text sources together (LIWC + UD) and the three sources together, at each level of feature granularity.

## Code

- `2026_Acoustic_analysis.ipynb` : speaker diarisation with pyannote, acoustic analysis with Praat (parselmouth) of the diarised and full recordings, then selection of the features by granularity level.
- `PCAandClustering.ipynb` : PCA and K-Means clustering of one feature table; creation of the combined tables of levels 1 to 3, `LIWC_UD_1.csv` to `_3.csv` (LIWC and UD features of the same level) and `LIWC_UD_Acoustic_1.csv` to `_3.csv` (LIWC, UD and acoustic features); comparison of all the tables of levels 1 to 4, for 2 to 4 components and 2 to 6 clusters, in `PCA_Clustering/clustering_comparison.csv`.

## Files

- `resources/features/`: lists of the features kept at each granularity level.
- `resources/200_first_patients/dialogues_analysis/`: one folder of feature tables per source; the combined tables are at the root of this folder.
- `resources/200_first_patients/PCA_Clustering/`: clustering results.
