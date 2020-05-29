# How to start:

Download the repository inside a non WSL folder (if you are using Windows). Run the RootReader with:
`./RootReader`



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

