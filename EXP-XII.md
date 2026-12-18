# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="880" height="1512" alt="e21a49ea-1c99-4eac-9574-ad6975145c69" src="https://github.com/user-attachments/assets/c28391a2-4e80-4956-a44f-1ba2678da3ae" />
<img width="1600" height="1138" alt="b3007ede-00ad-4c22-8336-33fce7ee9265" src="https://github.com/user-attachments/assets/fec32767-3503-4fa6-b414-2990b3ec30e1" />

# OUTPUT GRAPH :
<img width="1086" height="1600" alt="c76dc9dd-d47c-4367-946d-9a3b55780ef5" src="https://github.com/user-attachments/assets/f820a1f4-746f-4327-97a4-cf606f909708" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

