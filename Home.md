Welcome to the EEGcode wiki!

Where the front page only covers the standard single ERP, then the further analysis are described on the pages here. Analysis of ERP,whether it is gating or steady-state data, generally follow the same proceedure. However, in case of staedy-state and chirp data, then a wavelet convolution will be applied to represent the data in the frequency dimension.

The analysis of data from recording spontanoues activity uses the same artifact rejection and Butterworth filter as the scripts for all the ERP data, but from there the pipeline diverges.
The preprocessing utilises several functions from [AccuSleep](https://github.com/zekebarger/AccuSleep) which again uses functions from chronux, these are all included in the AccuSleep-master. Therefore it is recommended that the master is downloaded and unpacked in the matlab folder before using any of the accuplot functions.
