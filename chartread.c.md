This is where the magic happens!

First of all, Graeme Gill defines some typical chart reading terms:   
 
   * Step:   One test patch in a pass, usually labelled with a number.  
   * Pass:   One row of patches in a strip. A pass is usually labeled  
           with a unique alphabetic label.   
   * Strip:  A group of passes that can be read by a strip reader.  
           For an XY instrument, the strip is a complete sheet, and  
           a each pass is one column. The rows of an XY chart are  
           the step numbers within a pass.  
   * Sheet:  One sheet of paper, containing full and partial strips.  
           For an XY instrument, there will be only one strip per sheet.  


241 read_strips(). Surprise: reads all the strips    
... initializes the instrument  
720 if check_mode ok, then mode = inst_mode_ref_xy, rmode = 2  (line 720)  

823 if rmode == 2; read each sheet for xy mode  
851 for each sheet  
875 nloc = 3 (unless one strip or one patch)  
894 getting ready for first or next sheets  
915 holdrel? what is hold table?  
939 Allow user location of points xy_locate_start()  
958 For each location point xy_get_location() 

