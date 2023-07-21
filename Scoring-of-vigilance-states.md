# Preprocessing of data
There are two preprocessing scripts:

1a_fullfile_prepro_edf.m - takes EDF+ files directly

1b_fullfile_prepro_spike2 - takes a mat file produced through Spike2 and contains code for including data from motion sensors

## Script structure of both scripts

*(1a calls: blockEdfLoad.m, parse_taini_edf_annotations.m, filterEEG.m and accusleep_small.m)*

*(1b calls: filterEEG.m and accuplot.m)*

First section loads the data file

Second section divides data into the relevant channels. The 1b script has additional sections for loading the motion sensor data and the combining the EEG matrix.

The third section does the artifact rejection, filtering with a butterworth filter and baselining of the signal.

Fourth section plots the raw signal and the cleaned signal.

Fifth section plots the signal with Accuplot, which makes a spectrogram, a cumulated EMG signal, *(motion sensor data)* and the filtered signal in the bottom.

The last section is for saving either the filtered signal **1a** or a data structure containing the filtered signal and motion sensor data **1b**

# Scoring
Open the script State_scoring_24h_labels.m. This script is for semi-automatic scoring of the recordings and requires the Accusleep Master and the accuplot.m function to be downloaded and in your Matlab path.

First section calls a prompt for loading the data from the **1b** script above. If there is no motion sensor data the Mov variable can be set to 0. Then accuplot is called which gives four panels, from the top: a spectrogram of the data downsampled to 128 Hz with epoch lenghts of 1 second, the EMG trace averaged within each epoch, the motion sensor data (if it is used) and the raw EEG trace at the original sampling frequency.
![figure1](https://github.com/FrejaGam/EEGcode/assets/18525253/1e5be056-5965-40c5-8dfb-6b51b4af4c92)

Second section is averaging the data from the spectrogram within each epoch, doing a very crude artifact rejection and plots the mean of the spectrograms.

Third section finds changepoints in the data by calling the Matlab function findchangepts(). If the data is very noisy, then this section might not be very useful.


![figure1](https://github.com/FrejaGam/EEGcode/assets/18525253/1e5be056-5965-40c5-8dfb-6b51b4af4c92)
