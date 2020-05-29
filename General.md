# How to start:

Download the repository inside a non WSL folder (if you are using Windows). Run the RootReader with:
`./RootReader`

The selection is done with pressing the corresponding number and hitting "Enter".
"Start" starts the actualy process with the run Number you have chosen by selecting "2-> RunNumber".
If your data folder is named: `24_pos7_angle0_e14_ch32`
You need to select the runNumber: 24.

Generally, in order to work, you need to include a number in front of every folders name. This is called RunNumber. Files and Runs are selected by this number, so it should be unique.



***

## Input Files
Created by a [WaveCatcher](http://www.hep.ucl.ac.uk/pbt/wikiData/manuals/WaveCatcher/WaveCatcherFamily_V1.2.pdf), split 1000 events in one file, binary option on. For more details see WC config files.
All files are bundled into a folder with the runname as folder name. See:
[[images/in.png]]

## Output Files
The output depends on the settings in the read.C file. At its default, it will generate the following files:

 - waves.pdf : individual waveforms, printed eventwise for specific events (printing can be defined using booleans inside the read.C file, e.g. allowForcePrinting), mainly used to debug
 - RUNNAME.root: the root file containing all the calculated data, this will be used to carry out the analysis, also contains several histograms
 -  ChSum.pdf: channel-wise sum of all events in a run, mainly used for debugging
 - womSum.pdf: sums up all events belonging to a specific WOM, this is based on WOM-IDs. WOM= Wavelength-shifting Optical Module, see master thesis

[[images/out.png]]




## Folder structure:
The top level structure is:

[[images/folder.png]]

Inside the /src/ folder:

[[images/folder2.png]]

