# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1599" height="947" alt="e4a928f7-6926-4ee7-b2a8-188912de46fe" src="https://github.com/user-attachments/assets/cf9107a9-2121-46c9-9d2c-50d20cfde36b" />
<img width="896" height="1536" alt="3ee731c2-8833-4f16-b8d0-d6417a36b01e" src="https://github.com/user-attachments/assets/acc8a6ae-a586-4151-9ae5-5a54251b69fe" />

# OUTPUT GRAPH :
<img width="856" height="1300" alt="376f13ab-8422-4ff2-8350-37b23aaa9d71" src="https://github.com/user-attachments/assets/c2c02ba4-2425-4afb-9ffc-813795099a46" />

# RESULT :
The FIR filter was designed using Hanning window.
