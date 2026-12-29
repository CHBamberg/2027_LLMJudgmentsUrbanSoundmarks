# Soundmark Detection

This website provides additional data and code accompanying the article submission

Jakob Abeßer & Anna Kruspe: **How Much Acoustic Evidence Is in LLM
Judgments of Urban Soundmarks?**, currently under review

## Sound mapping between AudioSet and Soundscape Categories

The mapping between the 527 sound classes of the **PANN** SED model and the four soundscape categories is captured in [this file](data/class_labels_pann_soundscape_classes.csv)

## Soundmark score predictions by Llama-3.1-8B-Instruct model

[This file](data/soundmark_scores_with_metrics.csv) includes for all 52,700 (city, scene, sound) combinations the predicted soundmark score (between 0 and 1) as well as a textual justification by the model.

