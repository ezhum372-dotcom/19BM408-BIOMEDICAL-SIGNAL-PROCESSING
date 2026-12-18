# DESIGN OF DIGITAL BUTTERWORTH LOW PASS FILTER USING BILINEAR TRANSFORMATION
# Aim:

To design a digital Butterworth low pass filter using the bilinear transformation method in MATLAB satisfying the given constraints:

0.707≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.08;0.4π≤ω≤π

Assume sampling period T=1second.

# APPARATUS REQUIRED :
MATLAB software
Computer system

Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.4π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.707)=3" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.08)≈21.94" dB"

Sampling period:

T=1" second"

# THEORY :
The Butterworth filter is a maximally flat magnitude filter with no ripples in the passband and stopband.
The bilinear transformation converts an analog filter into a digital filter using the relation:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is done to compensate for frequency distortion introduced by bilinear transformation.
The steps involved are:

1)Prewarp digital frequencies to analog frequencies.  

2)Design analog Butterworth filter.
  
3)Convert analog filter into digital filter using bilinear transformation.
  
4)Plot magnitude and phase response.

# ALGORITHM :

1.	Specify passband and stopband edge frequencies.
2.	Convert digital frequencies to analog frequencies using pre-warping.
3.	Compute filter order and cutoff frequency using Butterworth approximation.
4.	Design analog Butterworth low pass filter.
5.	Convert analog filter into digital filter using bilinear transformation.
6.	Plot frequency response using freqz.
7.	Verify whether the filter satisfies the given constraints.

# MATLAB CODE :
<img width="1133" height="1600" alt="77c44944-6533-4d6c-82e6-8f5c225e52f1" src="https://github.com/user-attachments/assets/b49e4177-6b5d-4b02-8065-f051d7db9304" />
<img width="920" height="1292" alt="f15360e9-a0e5-4c38-91a0-4c8b85948014" src="https://github.com/user-attachments/assets/a95745cd-c0cf-4453-85a2-68186c3488af" />

# OUTPUT GRAPH :
<img width="832" height="1456" alt="bb342e1d-9f9d-4621-ba8d-d2cfc3a3cba3" src="https://github.com/user-attachments/assets/223fe1e4-a1e2-4c94-8ae9-175e4bdb56f5" />
<img width="770" height="1351" alt="9bf0a630-074b-448b-96d0-9f5b123f6761" src="https://github.com/user-attachments/assets/d613bf1e-d46e-4123-8150-69e7b42b924b" />
<img width="770" height="1351" alt="9bf0a630-074b-448b-96d0-9f5b123f6761" src="https://github.com/user-attachments/assets/d65fc150-d400-481d-bd1f-b46acf0d1522" />

# RESULT:
A digital Butterworth low pass filter satisfying the given constraints was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.



