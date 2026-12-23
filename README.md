<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/header-still.png">
    <img src="docs/header.gif" width="100%" alt="Two pixel-art people take turns talking. Each voice becomes a point on a chart, and its three nearest neighbors decide whose voice it is.">
  </picture>
</p>

This listens to a recording and guesses which of two people is talking, based on the pitch and tone of their voice.

I made it during the Harvard AI bootcamp in 2025. They gave us a starter notebook, and I filled in the audio cleanup, the pitch detection and the model.

## How well it works

I trained it on 10 recordings from each person, then tested it on 2 others from each.

| Speaker | Guessed right |
|---|---|
| `aew` | 93.8% |
| `axb` | 90.3% |

It makes a guess for every tiny slice of audio where someone is talking, not one guess per recording, so that's the percent of slices it got right.

## How it works

The code throws out the silent parts of each recording, then turns every slice that's left into 14 numbers. One is the pitch. The other 13 are MFCCs, which describe what a voice sounds like apart from how high or low it is.

To guess who's talking, it finds the 3 most similar slices from the training recordings and goes with whoever shows up most. That's K-nearest neighbors. I tried every K from 1 to 19, and 3 had the lowest error.

It's written in Python with librosa for the audio and scikit-learn for picking K.

## Try it

[Open the notebook in Colab](https://colab.research.google.com/github/samarth-ap/speaker-classifier/blob/main/speaker_classifier.ipynb), or just [read it here](speaker_classifier.ipynb) with the results already in it.

To run it yourself you'll need a Google account and a free Kaggle account. The notebook asks for your `kaggle.json` key so it can download the recordings, which are about 1.3 GB. Clear that cell's output before you share your copy, because it prints your key.

The recordings are from the [CMU Arctic dataset](https://www.kaggle.com/datasets/mrgabrielblins/speaker-recognition-cmu-arctic) on Kaggle.

## What I'd try next

It only knows two voices right now, and the test was small. I'd like to add more people and see how it does with recordings that aren't from a studio.
