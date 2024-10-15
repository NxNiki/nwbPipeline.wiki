Spike sorting is composed of spike detection, spike code calculation, and spike clustering. Spike detection creates `*_spikes.mat`, spike code calculation creates '*_spikeCodes.mat', and spike clustering creates `times_*.mat`. This is only for microchannels, as macro ones do not detect spikes due to low sampling frequency (and perhaps the nature of electrodes).

As the input CSC files may have multiple segments (_<suffix>), we will combine the raw CSC voltage signals and do spike sorting (spike detection and spike clustering). Spikes across the segments are combined in one file as the output of spike detection. 

If not enough spikes are detected, spike clustering will be skipped, and no times_*.mat file will be created. In this case, linear interpolation in LFP extraction still removes the spikes from the raw signals. 

## Input Data:

```
Experiment<exp_id>
  - CSC_micro
    - G[A-D][1-8]-<channel_name>_<suffix1>.mat
    - G[A-D][1-8]-<channel_name>_<suffix2>.mat
    ...
```

## Output Data:

```
Experiment<exp_id>
  - CSC_micro_spikes
    - G[A-D][1-8]-<channel_name>_spikes.mat
    - G[A-D][1-8]-<channel_name>_spikeCodes.mat
    - times_G[A-D][1-8]-<channel_name>.mat
```
