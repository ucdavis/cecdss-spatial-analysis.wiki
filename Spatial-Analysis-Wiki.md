Order of Processing

#extract_chunks.R 
*Run this code on HPC. It requires at least __ hours. Log the variables geolocatedDEMIDs and combinedIDs since the entire code will not be executed.

#extract_check_batches.R
*Run this code on HPC. This code finishes the previous piece of code using a loop.
*It will not execute in one session. It will check existing csv files before processing and write to csv after processing. 
*It is important not to change the group size during processing. 
*All groups were processed by queuing up 3 versions of the identical code.

#combine_groups.R
*Run this code on a personal computer. It took a handful of hours. 
*For the first run, blank clusters (no data) were not deleted. If desired, blank clusters could be deleted to speed up processing.

#additional_attributes.R
*Run this code on a personal computer. 
*Rasterizing the vector data enables the code to be run much more quickly, and it is possible to run on a personal computer