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
Open the script *State_scoring_24h_labels.m*. This script is for semi-automatic scoring of the recordings and requires the Accusleep Master and the accuplot.m function to be downloaded and in your Matlab path.

First section calls a prompt for loading the data from the **1b** script above. If there is no motion sensor data the Mov variable can be set to 0. Then accuplot is called which gives four panels, from the top: a spectrogram of the data downsampled to 128 Hz with epoch lenghts of 1 second, the EMG trace averaged within each epoch, the motion sensor data (if it is used) and the raw EEG trace at the original sampling frequency.
![figure1](https://github.com/FrejaGam/EEGcode/assets/18525253/1e5be056-5965-40c5-8dfb-6b51b4af4c92)
Sleep is charaterized by low EMG and high delta power (a lot of yellow in the bottom of the spectrogram)

Second section is averaging the data from the spectrogram within each epoch, doing a very crude artifact rejection and plots the mean of the spectrograms.

Third section finds changepoints in the data by calling the Matlab function findchangepts(). If the data is very noisy, then this section might not be very useful. Example of changepoints in the EEG (left) and EMG (right) is shown below:
![image](https://github.com/FrejaGam/EEGcode/assets/18525253/aa50cef3-5f27-4beb-a593-b88b283df950)

Fourth section, here the epochs are actually divided into awake and sleep. The IA (acronym of Intervals Awake) variable is for writing which epochs contain awake signal. This can be done using either the cpEEG or cpEMG vectors from the section above, alternatively the epoch numbers can be used directly. The sleep epochs are defined as the epochs not included in the IA.
Figure 5 shows two panels, top: active epochs, bottom: sleep epochs. Below is an example:
![image](https://github.com/FrejaGam/EEGcode/assets/18525253/318d4647-0258-4313-9b77-7cfff9d30a9f)
It should be noted that REM sleep can look like awake in this view, but during REM the muscle are relaxed, so the EMG is low and it might be possible to see that REM is specifically in the theta range (4-8 Hz, mostly ~7 Hz) of the spectrum.

Fifth section scores the awake states. This loop first checks boundaries for noise set by you and then goes through the epochs labelled as awake and scores them as either 
- a: awake/active, high delta 
- b: awake, independent of activity, high theta 
- c: awake/inactive, high alpha

There are two extra labels N (noise) for data that is out of bounds and U (unscored) for data that does not fit any of the definitions above.
Figure 6 plots the labels as ASCII a=97, b=98, c=99, N= 78.
![image](https://github.com/FrejaGam/EEGcode/assets/18525253/6f99ffd2-ef2a-4bb5-a638-600c9ad008e6)

Sixth section makes a new average of spectral power for the sleep epochs and plots it in figure 7.

Seventh section scores the sleep states. Similar to the 5th section, boundaries for noise are defined first and the epochs are labelled according to the relative distribution of power in the spectrum.
- l: REM sleep, manual set boundary
- m: high power in the low delta band
- n: less power
- o: least power of the sleep epoch

The label U and N are included here as well.
Figure 8 plots all labels from both awake and sleep.
![image](https://github.com/FrejaGam/EEGcode/assets/18525253/d0e0a438-c5e4-459f-9df9-fc7be65cfd01)

Eigth section is for checking if the labelled epochs look as expected.

Ninth section prepares the data for saving

Tenth section saves the data, the below sections are for checking any video data if it is synchronized to the recording. From here the labels can be analysed for number of each label and sequence.

Eleventh section is for loading video and a .csv file with time stamps for frames.

Twelfth section visualises frames of interest

# Distributing data
The script *Distribute_epoch.m* loop over the folder of the label files and the preprocessed data. It first loads the label files from the scoring, the data from the preprocessing and distributes the preprocessed data into a cell according to the label. Then writes everything into a structure and saves it per individual file.

Once the data has distributed into states analysis of Coherence, DFA/fEI, [FOOOF](https://fooof-tools.github.io/fooof/#), and PACz can be done according to state.