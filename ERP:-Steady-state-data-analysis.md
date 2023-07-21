This page describes the pipeline for analysing SSVEP (steady-state) VEP data with three different experimental conditions and three groups. The analysis will also apply to ASSR data and chirps (both visual and auditory). However, the number of experimental conditions (stimuli) might need to be changed, along with time window and freqeuncy range.

# Matlab (preprocessing)
Open the script 3_1_fullfile_SSVEP_prepro.m, the first four code blocks are the same as for ERP and gating.

In the first block the data is loaded in and parsed, and the sampling frequency is extracted from the .edf as fs

In the second block the triggers of the data file are plotted.

In the third block the relevant triggers should be chosen from the plot produced in block two. Further the relevant channels are converted from cell to array and put into one big array, and the raw data is plotted in figure 2. Then a time window around the trigger is defined.

In the fourth block the raw signal is filtered and artifacts are removed. Pay attention to line 100 where the baseline is defined.

*This next part contains the wavelet convolution*

In block five the parameters for the wavelet convolution are set. The range of the frequency spectrum with the number of ‘steps’. The range of cycles and the time window for the Morlet wavelet. Further the data is reshaped.

In block six the convolution is carried out the baseline is set in line 163. After the for-loop a figure is created of the results. This is repeated for the number of stimulation frequencies.

Block seven, same as six

Block eight same as six

Block nine saves the new created colormaps.

# Matlab (permutation analysis)
*Permutation is made as a control for the effects, this is done for each batch in script perm and then saved in one folder for the entire study.*

Open the script 3_2_Averaging_SS_perm.m

The first block loads the data along with parameters such as the time window and frequency range used for the convolution in the previous script 3_1_fullfile_SSVEP.m

The second block loads the data from the relevant channels into one big array.

The third block does 100 random permutations and assignments of data into groups. Essentially the data is randomly assigned to the groups to act as a control for random effects.

The fourth block calculates the difference between test groups and control group for the randomly assigned data. This will be referred to as the Fake data going forward. The means and standard deviations are computed for the Fake groups.

The fifth block computes significant clusters, based on z-statistics, in the Fake data and plots a histogram of the sizes, with the threshold as a red line. The threshold is saved into the final structure S which will be saved in the next block.

The sixth block, the means of the real groups are computed and so is the difference between the test groups and control group. This is all put into S and saved.

The last line of code is an example for how to plot a colour map of the computed mean differences.

*Next the files for all batches are read into one script and a z-map is created to threshold the differences that significant relative to the random permutation.*

Open the script 3_3_Averaging_SS_perm_ave.m

The first block loads each of the data files created in the previous script, and load all parameters.

The second block creates a figure of the same condition for each batch.

The third and fourth block concatenates the data from the batched into each test group and makes figures of the experimental conditions.

The fifth and sixth block does the z-statistics for the real and fake data. Then the number of significant islands are found and visualised in a figure. 

