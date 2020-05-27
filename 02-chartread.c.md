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
332 initialize the instrument  
720 if check_mode ok, then mode = inst_mode_ref_xy, rmode = 2   

823 if rmode == 2; read each sheet for xy mode  
851 for each sheet  
875 nloc = 3 (unless one strip or one patch)  
894 getting ready for first or next sheets  
917 hold paper, xy_sheet_hold()? Probably flatten paper onto the bed 
939 Allow user location of points if xy_locate_start() == ok, then proceed    
958 For each location point xy_get_location(), locate patch (coordinates) with the sight   
1015 convert point locations to navigation values  
1064 read the sheet patches, read_xy()  
1104 release table and reset head, xy_clear  
1126 continue to next sheet  

2182 main  
2254 process arguments  
2512 setup output file (.ti3), write out all  



