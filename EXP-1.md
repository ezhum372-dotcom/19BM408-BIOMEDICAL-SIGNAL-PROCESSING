# GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program

# MATLAB CODE:

<img width="1349" height="1600" alt="69dcb8b5-0dd1-4fdf-b87e-311ade524824" src="https://github.com/user-attachments/assets/5d84717d-da34-4948-a9ac-a7034e308365" />
<img width="1177" height="1600" alt="419459a5-591a-4866-b3f9-80153c5cae6a" src="https://github.com/user-attachments/assets/40b8ce74-c991-4806-9721-9e78d39ebfac" />

# OUTPUT GRAPH:
<img width="750" height="1298" alt="651b4373-b629-4c0b-9a4f-3ff07b047978" src="https://github.com/user-attachments/assets/c06f1f0e-4b20-4844-afc8-e7b95ed12b4d" />
<img width="851" height="1305" alt="6948e15f-4cdf-4b31-bae5-60f434439930" src="https://github.com/user-attachments/assets/ebddf070-8184-4e88-b294-69e83fb972b2" />


# Result :
Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.



