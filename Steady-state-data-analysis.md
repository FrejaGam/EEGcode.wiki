# Matlab (preprocessing)
Open the script fullfile_SSVEP_prepro.m, the first four code blocks are the same as for ERP and gating.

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
Permutation is made as a control for the effects, this is done for each batch in script perm and then saved in one folder for the entire study.

Next the files are read into one script and a z-map is created to threshold the differences that significant relative to the random permutation.
