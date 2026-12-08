# EXPERIMENT 1(B): ANALYSIS OF DFT WITH AUDIO SIGNAL

## AIM
To analyze an audio signal in the frequency domain by computing its Discrete Fourier Transform (DFT) using SCILAB.

## APPARATUS REQUIRED
- Personal Computer (PC)
- SCILAB software
- Audio signal (.wav file)
- Microphone or recorded audio file

## THEORY

The Discrete Fourier Transform (DFT) is used to convert an audio signal from the time domain into the frequency domain.

It helps identify the different frequency components present in an audio signal.

The DFT is mathematically represented as:

\[
X(k)=\sum_{n=0}^{N-1}x(n)e^{-j2\pi kn/N}
\]

Where:

- x(n) = Input audio signal
- X(k) = Frequency-domain representation
- N = Number of samples
- k = Frequency index

The magnitude spectrum represents the strength of different frequency components in the audio signal.

## PROGRAM

```scilab
clc;
clear;
close;

// Read audio signal
[x, fs] = wavread("audio.wav");

// Convert stereo audio into mono
if size(x,2) == 2 then
    x = (x(:,1) + x(:,2))/2;
end

// Number of samples
N = length(x);

// Calculate DFT using FFT
X = fft(x);

// Calculate magnitude spectrum
M = abs(X);

// Frequency axis
f = (0:N-1)*(fs/N);

// Time axis
t = (0:N-1)/fs;

// Display audio information
disp("Sampling Frequency:");
disp(fs);

disp("Number of Samples:");
disp(N);

// Plot time-domain signal
scf(1);
plot(t,x);
xtitle("Audio Signal in Time Domain","Time (Seconds)","Amplitude");
xgrid();

// Plot frequency-domain signal
scf(2);
plot(f(1:floor(N/2)),M(1:floor(N/2)));
xtitle("DFT Magnitude Spectrum of Audio Signal","Frequency (Hz)","Magnitude");
xgrid();
```

## INPUT

- Audio file: `audio.wav`
- The audio file must be placed in the same working directory as the SCILAB program.
- Supported input format: WAV audio file.

## OUTPUT

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/725af8a7-e3f3-42fa-b901-8edba290dedb" />

## RESULT

Thus, the DFT analysis of the given audio signal was successfully performed using SCILAB. The time-domain waveform and frequency-domain magnitude spectrum were obtained and analyzed to identify the frequency components present in the audio signal.
