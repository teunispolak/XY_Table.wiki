The goal of XY_Table is to build a XY scanning table for the i1Pro for much less than the 3000$ price tag of the i1io scanning table.  

Argyll supports three XY Xy scanners: Spectrolino, Spectroscan...  The i1io scanning table for the i1Pro and i1Pro2 spectrophotometers is not supported, only the handheld versions of the i1Pro are supported.

The file src/spectro/chartread.c contains the high level functions for scanning a profile test chart. It has separate sections for spot reading a single sample, for scanning charts strip by strip and for scanning multiple sheets with a xy scanning table. Argyll controls the xy table with functions like hold_sheet() and release-sheet(). 

But what if we want Argyll to control a handheld i1Pro fixated to an unsupported xy table? There are two options:
1. Modify the existing Argyll i1Pro drivers to also control the xy table, similar to how Argyll controls for example the Spectrolino xy scanner  
2. Use the Argyll i1Pro drivers as is and program the xy table autonomously - independent from Argyll

The first option has the advantage of full automation: the only manual action is to accurately position the scanner head on the first sheet of the test profile. The advantage of the second option is that having the scanner independent from the xy table allows other scanning instruments to be used than just the i1Pro. The design of XY_Table is based on the second option.  

