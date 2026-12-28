# Audio Amplifier & Equalizer

An audio circuit that lets you change how a speaker sounds using separate bass, midrange, and treble knobs, along with an overall volume control.

The idea was pretty simple: take an audio signal, adjust different parts of the sound, and amplify it enough to play through a speaker.

## How it works

The circuit splits the incoming audio into three parts:

- **Bass:** the lower sounds.
- **Midrange:** the middle frequencies, where much of a voice sits.
- **Treble:** the higher sounds.

Each part has its own knob to adjust its level. The signals are then combined and sent through an amplifier to drive an 8 Ω speaker.

Op-amp buffers help keep the controls from interfering with the filters.

## Building and testing

This project involved designing the circuit, simulating it, building it on a breadboard, and comparing measurements with the calculations.

Testing focused on whether the filters separated the frequencies correctly, whether the knobs adjusted the signal as intended, and whether the amplifier supplied enough power.

## Results

The speaker played audio, and turning the knobs made noticeable changes to the sound. The amplifier also exceeded the 400 mW output target at all three test frequencies.

## Full report

The [project report](https://github.com/user-attachments/files/36569778/Audio.Equalizer.Final.Report.1.pdf) includes the circuit diagram, calculations, and test results.
