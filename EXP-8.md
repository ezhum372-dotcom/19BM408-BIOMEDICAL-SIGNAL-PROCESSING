# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1599" height="1386" alt="bc5f82f4-860c-468d-b62e-f50636712481" src="https://github.com/user-attachments/assets/0ef8fcc1-caba-4194-88d3-df4057e02e37" />
<img width="807" height="1417" alt="29788e89-6be1-457e-b8fa-d45f634aa0ac" src="https://github.com/user-attachments/assets/06073b1a-226c-4fbd-b6a4-891572a6a229" />

# OUTPUT GRAPH :
<img width="1028" height="1600" alt="2300c9b2-d42b-42a7-a667-1e564d56681c" src="https://github.com/user-attachments/assets/1ce17dda-9611-44f0-8957-d2df7f33af86" />
<img width="832" height="1485" alt="eb693b16-82e9-4d29-a7f9-cdaec00129b6" src="https://github.com/user-attachments/assets/c75ba548-9030-4784-bf9b-706dafe909f5" />

# RESULT :
The FIR filter was designed using Hamming window .

