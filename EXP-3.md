# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:
<img width="872" height="1300" alt="4c97356a-7b31-4e6e-9f66-bb4c90b16abe" src="https://github.com/user-attachments/assets/12cc2cd7-b3d3-4b53-a60e-b161aaeabd4d" />
<img width="1211" height="1600" alt="6e25bb4c-e56a-4f67-9c99-a9070e9a2ea4" src="https://github.com/user-attachments/assets/950db0b9-714a-4492-89bd-b8af589b84d9" />


# OUTPUT GRAPH :
<img width="904" height="1528" alt="57871e64-06ce-4bf5-9956-dfa923df4e01" src="https://github.com/user-attachments/assets/543051b1-a5a9-4afb-93ae-8648b069781e" />
<img width="1063" height="1600" alt="e67216e3-86c7-4ff0-8226-04c4700a2628" src="https://github.com/user-attachments/assets/79cbe9ae-0baf-4cab-8b27-5951fb922903" />

# RESULT:
Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Time (DIT) FFT algorithm in MATLAB.


