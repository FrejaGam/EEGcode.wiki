There are two preprocessing scripts:

1a_fullfile_prepro_edf.m - takes EDF+ files directly

1b_fullfile_prepro_spike2 - takes a mat file produced through Spike2 and contains code for including data from motion sensors

# Script structure of both scripts

*(1a calls: blockEdfLoad.m, parse_taini_edf_annotations.m, filterEEG.m and accusleep_small.m)*

*(1b calls: filterEEG.m and accuplot.m)*

First section loads the data file

Second section divides data into the relevant channels. The 1b script has additional sections for loading the motion sensor data and the combining the EEG matrix.

The third section does the artifact rejection, filtering with a butterworth filter and baselining of the signal.

Fourth section plots the raw signal and the cleaned signal.

Fifth section plots the signal with Accuplot, which makes a spectrogram, a cumulated EMG signal, *(motion sensor data)* and the filtered signal in the bottom.

The last section is for saving either the filtered signal **1a** or a data structure containing the filtered signal and motion sensor data **1b**
