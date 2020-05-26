##### src/spectro/insttypes.c 
This file defines the possible types of devices and instruments. Think of i1Pro, i1Pro2, all sorts of Spyders etc.  
typedef devType  
  
  
##### src/spectro/inst.c
Defines the abstract base class for common color instrument interface and other common instrument stuff.  
typedef inst_code, inst_mode and inst2_capability, amongst others.
  
##### src/spectro/i1pro.c
Contains the Gretag i1Monitor and i1Pro related functions, e.g. i1pro_determine_capabilities(), i1pro_read_strip(), inst_code i1pro_calibrate()   
typedef struct i1pro
  
##### src/spectro/i1proimp.c
Contains the i1Pro implementation functions: a lot of defines for instrument settings and whispering to EEproms.  


