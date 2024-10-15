Run MontageConfigUI to start the Matlab GUI and set the montage labels (a mapping between channel and brain area) for micros, macros, and misc channels. The montage information will be saved in a JSON file for each experiment, as it may change across experiments, even for the same patient.

The montage information is also used to name the output files in unpacking (This is needed for the IOWA data). A mapping between brain area and raw .ncs files will be saved in a channelFileNames.csv in the unpacked folder.

It will also create a config file to set up Neuralyx and BlackRock, automating the electrode configuration process.

Output files:

The UI will save the setting to a JSON file:

montage_Patient-<patientId>_exp-<expId>_<datetime>.json

`{
 "PatientID": "1702",
 "ExperimentID": "46",
 "Headstages": {
   "GA": {
     "Port1": {
       "Micros": 8,
       "BrainLabel": "LPSP"
     },
   …

 "macroChannels": [
    [
      "LPSP",
      1,
      4
    ],
   …

"miscChannels": [
    [
      "REF",
      5,
      6
    ],
    [
      "Biploar1",
      29,
      30
    ]
  ]
}
`