# Matlab (preprocessing)
Open the script fullfile_gating.m

The first block is the same as for ERP, it will ask for the datafile and load it.

The second block extracts the sample rate and draws the triggers recorded. *(the trigger numbers don’t vary between trials for VEP, but they might for AEPs, it’s something with Avisoft )*

The third block delimits the triggers related to each inter stimulus interval (ISI). If this has been recorded with visual stimuli there will be set triggers for the second stimulus. Otherwise, relevant ISIs are set in block five.

The fourth block extracts the data for each channel and combines the channels into one large matrix. Further it creates a figure of four channels to give an overview of the data quality.

The fifth block cuts around the relevant interval for triggers for each channel, and makes one matrix of the data.

The sixth block does the filtering of the data along with averaging and artifact rejection. The filtering takes the two stimuli into account.

The seventh block is a figure of the raw data and the filtered data. If the filtered data is a straight line, then the thresholds for artifact rejection are most likely set wrong.

The eighth block draws the different ISIs for one channel. These should all have one large first response and then the second response should increase in amplitude with the length of the ISI. If the first response is not visible the triggers might be wrong or shifted (primarily a problem when using Avisoft.)

The last block is for saving the ERP data and printing the number of artifact rejected trials (can be copy-pasted to an excel file). The ID variable is set to extract the animal number from the name of the .edf file. The path1 variable can be used to specify the path for the saved file. The variable IDs can be used to add a suffix related to experiment such as batch or other relevant info. The suffix should be the same for data that needs to be averaged.

