# Matlab (preprocessing)
Open the script 2_1_fullfile_gating.m

The first block is the same as for ERP, it will ask for the datafile and load it.

The second block extracts the sample rate and draws the triggers recorded. *(the trigger numbers don’t vary between trials for VEP, but they might for AEPs, it’s something with Avisoft )*

The third block delimits the triggers related to each inter stimulus interval (ISI). If this has been recorded with visual stimuli there will be set triggers for the second stimulus. Otherwise, relevant ISIs are set in block five.

The fourth block extracts the data for each channel and combines the channels into one large matrix. Further it creates a figure of four channels to give an overview of the data quality.

The fifth block cuts around the relevant interval for triggers for each channel, and makes one matrix of the data.

The sixth block does the filtering of the data along with averaging and artifact rejection. The filtering takes the two stimuli into account.

The seventh block is a figure of the raw data and the filtered data. If the filtered data is a straight line, then the thresholds for artifact rejection are most likely set wrong.

The eighth block draws the different ISIs for one channel. These should all have one large first response and then the second response should increase in amplitude with the length of the ISI. If the first response is not visible the triggers might be wrong or shifted (primarily a problem when using Avisoft.)

The last block is for saving the ERP data and printing the number of artifact rejected trials (can be copy-pasted to an excel file). The ID variable is set to extract the animal number from the name of the .edf file. The path1 variable can be used to specify the path for the saved file. The variable IDs can be used to add a suffix related to experiment such as batch or other relevant info. The suffix should be the same for data that needs to be averaged.

# Matlab (group level analysis)
Open the script 2_2_Averaging_gating.m (this script calls the function shadederrorbars.m)
This script is very similar to the averaging script for ERP. The primary difference is the length of the time vector T.

The first block loads data with the relevant name suffix written in line 11, the asterix * is a placeholder.

Block two concatenates the channels for animals in each group for each inter-stimulus interval (ISI). As the ISI is the first dimension of each data matrix. The matrix has the three dimensions: ISI,signal,channel . There will be 7 levels of the ISI dimension for auditory stimuli and 5 levels for visual stimulation. In this block there is one figure for the means of each group and a figure for the mean±SD.

The third block plots each channel for visual inspection.

The fourth block plots the mean of the WT group for the ISI chosen in block two, with rulers for defining the first and second pulse. Both pulses should include the P1 and the N1. Gating is calculated as the distance between P1 and N1 for the second response divided by the P1N1 distance for the first response.

The fifth block computes the gating for each animal is all groups as one long vector called SenGat. This vector can then be copy-pasted to an excel sheet and assigned to the right group, and then loaded into a relevant programme for statistics.
