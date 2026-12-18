# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1600" height="925" alt="2e1c2661-a208-4561-8f97-e47c336eb694" src="https://github.com/user-attachments/assets/35c4b907-2951-49ab-b450-1e26faaa87ef" />
<img width="1174" height="1600" alt="d1995957-dca6-4158-9974-58f7054fa597" src="https://github.com/user-attachments/assets/98cd372a-15b6-4aee-9bd5-9d622829bed3" />

# OUTPUT GRAPH :
<img width="867" height="1600" alt="65cccb98-a774-40f9-9466-b6425ec2b886" src="https://github.com/user-attachments/assets/4064043d-b778-4100-9d4d-d1b14240450c" />

# RESULT :
The FIR filter was designed using Rectangular window.
