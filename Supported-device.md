
Neuralynx

Input files: Neuralynx creates new recording files every two hours, which leads to multiple .ncs files with suffixes in long-duration recordings. New files are also created if the experimenter pauses and restarts the recording. This pipeline will create a single .mat file with the same filename for each .ncs file.

Different file types for Neuralynx:

NCS contains the sampled signal for one channel
NEV contains events
NSE contains spikes and waveforms for mono-electrodes
NTT contains spikes and waveforms for tetrodes
BlackRock

BlackRock saves all channels in a single file with the extension .nsX (X: 2, 3, 5, etc). The old function of reading Blackrock data is cumbersome. This is replaced by an open-source Matlab toolbox: https://github.com/BlackrockNeurotech/NPMK/tree/master/NPMK. It allows reading data by channel thus simplifying the chunking logic and same memory usage.

The BlackRock data also contains the electrode names but is inconsistent with this pipeline's convention. This means we need to rename the file names for the unpacked data with the Montage configuration file (see [Set Montage](https://docs.google.com/document/d/1gPHFlYdrh1WruRFwMykUbRNz7vhzfaiVfzC6ZU6d4N8/edit#heading=h.ref7kvet9bts)).

Save a single file called ns5 (30 kHz micro) for all channels.
Ns3 at 2 KHz.
Ns2 at 1 KHz.

Has channel numbers and electrode names. 

Can input channel name into the raw files.