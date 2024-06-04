Order of Processing

*extract_chunks.R 
     # run this code on HPC. requires at least __ hours. Log the variables geolocatedDEMIDs and combinedIDs, since the entire code will not execute.
*extract_check_batches.R
     # run this code on HPC. This code finishes the previous piece of code using a loop.
     # It will not execute in one session. It will check existing csv files before processing and write to csv after processing. 
     # It is important not to change the group size during processing. 
     # All groups processed by queuing up 3 versions of the identical code
*combine_groups.R
     # run this code on a personal computer. Took a handful of hours. 
     # Did not delete blank clusters (no data). If desired, blank clusters could be deleted to speed up processing.
*additional_attributes.R
     # run this code on a personal computer. 
     # Rasterizing the vector data enables the code to be run much more quickly and it is possible to run on a personal computer