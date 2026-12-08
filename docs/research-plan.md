# Music Stimulation Analysis

## Research question

Can a supervised machine-learning model predict
perceived musical arousal from acoustic features?

## Initial objective

Develop and evaluate an audio-based arousal
regression model using the DEAM dataset.

## Input

Acoustic features extracted from audio recordings.

## Target

Human-annotated mean musical arousal.

## Evaluation

- Mean Absolute Error
- Root Mean Squared Error
- R-squared
- Spearman rank correlation

## Methodological requirements

- Independent test set
- Artist-aware dataset splitting
- No popularity or fandom-based features
- Reproducible preprocessing
- Comparison against a naive baseline
- Transparent reporting of unexpected results

## Outside the initial scope

- Next.js website
- Spotify integration
- Artist leaderboards
- Personalization
- Actual sleepiness prediction
- Character design
- User accounts
- Production database