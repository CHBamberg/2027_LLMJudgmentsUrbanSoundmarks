# Overview

This website provides additional data and code accompanying the article submission

Jakob Abeßer & Anna Kruspe: **How Much Acoustic Evidence Is in LLM Judgments of Urban Soundmarks?**, currently under review

## Mapping of AudioSet sound classes to soundscape categories

[`data/class_labels_iso_soundscape_classes.csv`](data/class_labels_iso_soundscape_classes.csv) assigns each of the
527 AudioSet sound classes of the PANNs sound event detection model (CNN14) to one of seven source categories
derived from the sound source taxonomy of ISO/TS 12913-2:2018:

| Category | Number of sound classes |
|---|---|
| `voice_music` | 183 |
| `sound_quality_channel` (sound qualities and channel artifacts outside the ISO source taxonomy) | 85 |
| `mechanical_domestic` | 75 |
| `biophonic` | 65 |
| `human_social` | 58 |
| `traffic_transport` | 44 |
| `geophonic` | 17 |

| Column | Description |
|---|---|
| `index`, `mid`, `display_name` | AudioSet sound class (PANNs output index, AudioSet ontology ID, class name) |
| `classification_iso` | Category used in the article |
| `classification_old` | Earlier four-category grouping (anthropophonic, biophonic, geophonic, miscellaneous), kept for reference |
| `reasoning` | Short rationale for each assignment |

## LLM soundmark scores and context metrics

[`data/soundmark_scores_with_metrics.csv`](data/soundmark_scores_with_metrics.csv) contains one row for each of the
52,700 combinations of 10 cities, 10 acoustic scenes (TAU Urban Acoustic Scenes 2019) and 527 sound classes.

| Column | Description |
|---|---|
| `city`, `scene`, `sound_class` | Combination (sound class as AudioSet class name) |
| `soundmark_score` | Soundmark likelihood predicted by Llama-3.1-8B-Instruct (between 0 and 1) |
| `explanation` | Textual rationale given by the model |
| `N_events` | Number of events of this sound class detected in the recordings of this city and scene |
| `T` | Scene typicality |
| `S` | Acoustic prominence |
| `U` | Spatial uniqueness (defined per scene and sound class, so identical for all cities) |

Notes:
* Scores are the raw model outputs. One output (90) lies outside the valid range; the analysis caps scores at 1.
* The regression experiments use only the 3,467 combinations with at least one detected event (`N_events >= 1`,
  214 sound classes). For the other combinations, `T` is 0, and `U` is empty if the sound class was not detected
  in that scene in any city.
