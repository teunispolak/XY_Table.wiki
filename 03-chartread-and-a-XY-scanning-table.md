The goal of XY_Table is to build a XY scanning table for the i1Pro at a much more affordable price level than the 3000$ pricetag of the i1io scanning table.  

Argyll supports three XY Xy scanners: Spectrolino, Spectroscan...  The i1io scanning table for the i1Pro and i1Pro2 spectrophotometers is not supported, only the handheld versions of the i1Pro are supported.

The file src/spectro/chartread.c contains the high level functions for scanning a profile test chart. It has separate sections for spot reading a single sample, for scanning charts strip by strip and for scanning multiple sheets with a xy scanning table. Argyll controls the xy table with functions like hold_sheet() and release-sheet(). 


