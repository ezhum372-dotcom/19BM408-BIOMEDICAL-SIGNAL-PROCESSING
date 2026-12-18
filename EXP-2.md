# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :

<img width="1429" height="1600" alt="08935b29-4585-4966-a5a5-3967f2dec6f1" src="https://github.com/user-attachments/assets/996f8790-c64b-457d-bdb3-4535f79adf58" />
<img width="1458" height="1600" alt="63df9853-cbcd-40fb-a96b-6a238aafd927" src="https://github.com/user-attachments/assets/1cb059b7-bfc9-4166-aaa1-683f5962d08a" />


# OUTPUT GRAPH :
<img width="824" height="1336" alt="79cf26b1-523f-4936-b741-a8a6ef39d869" src="https://github.com/user-attachments/assets/070e7774-5ac1-4d44-be51-75db47d8e045" />
<img width="880" height="1384" alt="06e8a5b7-e855-4e5d-b4ab-adf835533609" src="https://github.com/user-attachments/assets/99f77eb9-a4a8-4dc6-8c52-344bca4bc42c" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



