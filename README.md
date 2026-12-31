# harmonizer

## how to use it

This project allows a user to input an audio recording, a key, and some harmonization parameters. It outputs a harmonized version of the recording.

You can use the harmonizer in the harmonizer.ipynb notebook by calling the harmonize function. Specify a key and harmonization array (see notes.ipynb, or create your own array).

## how it works

This project can kind of be divided into three main parts:

- ** Fundamental Tracker:** To harmonize a note, the fundamental frequency estimator first identifies the note being harmonized.
- **Phase Vocoder:** To harmonize the note, the phase vocoder shifts the pitch of a recording (or parts of a recording) by a given interval.
- **Tonality System:** For the harmonies to make musical sense, we need a system to encode musical harmonies and key centers.

### fundamental tracking

### phase vocoder

### tonality system

## why i made it

This project was made for my final project in Stanford's MUSIC 320 class (Audio Signal Processing). I play the saxophone and have often been fascinated with the work of horn players who use live harmonizers to create beautiful music (e.g. Andris Mattson, Tivon Pennicott, Ben Wendel, Josh Johnson). This was a natural way to create something I've wanted to experiment with for my own musical goals, while also completing an assignment for school.
