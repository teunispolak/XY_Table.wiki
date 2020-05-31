The goal of XY_Table is to build a xy scanning table for the i1Pro for much less than the 3000$ price tag of the XRite i1io.  

Argyll supports three xy scanners: Spectrolino, Spectroscan and ...  The i1io scanning table for the i1Pro and i1Pro2 spectrophotometers is not supported.

The file src/spectro/chartread.c contains the high level functions for scanning a profile test chart. It has separate sections for reading a single patch, for scanning charts strip by strip and for scanning multiple sheets with a xy scanning table. In the case of a xy scanner like the Spectrolino, Argyll controls both the read-actions of the scanner and the movements of the head on the xy table. 

But what if we want Argyll to control the read actions of an i1Pro which is mounted on a xy table which Argyll does not support? How are we then going to control the head movements? There are two options:
1. Modify the existing Argyll i1Pro drivers to also control the xy table, similar to how Argyll controls the Spectrolino   
2. Use the Argyll i1Pro drivers as is and program the xy table autonomously - independent from Argyll

The first option has the advantage of full automation: the only manual action is to accurately position the scanner head on the first sheet of the test profile. The advantage of the second option is the possibility to use the xy table in combination with other scanning instruments than just the i1Pro. 

The design of XY_Table is based on the second option.  

