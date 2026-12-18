# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
<img width="1522" height="1600" alt="6167e137-5dc7-4576-8666-edee34d7dad3" src="https://github.com/user-attachments/assets/0ed08ac3-cc68-46c7-9596-18f0d3e5fc6f" />
<img width="1077" height="1600" alt="530e6277-0ceb-45a7-b9c6-2dd2a6088197" src="https://github.com/user-attachments/assets/8359b62c-12f1-4aa9-82ae-02318ee9e745" />


# OUTPUT GRAPH :
<img width="782" height="1285" alt="56d759d0-cc01-44f5-9d54-5afc1ecf73df" src="https://github.com/user-attachments/assets/7611b056-b5e7-450f-b7e8-85cb56ec9008" />
<img width="904" height="1392" alt="774124b5-f22b-460b-84f5-376f305dde00" src="https://github.com/user-attachments/assets/ef24697f-dfde-4a00-b609-c386a35f5bfd" />

# RESULT :
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Frequency (DIF) FFT algorithm in MATLAB.

