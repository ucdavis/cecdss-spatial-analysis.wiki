Order of Processing

#extract_chunks.R 
*Run this code on HPC. Log the variables geolocatedDEMIDs and combinedIDs since the entire code will not be executed.
*residue_by_treatment.csv and FCID2018_masked_V6.tif files can be found here: https://ucdavis.box.com/s/aepjeh9tey0an64j996pqx6xgtiue77y. They are read in the first portion of the code. Intermediate csv files can be saved to the working directory or wherever is convenient.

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
*Attribute raster and vector files can be found here: https://ucdavis.box.com/s/3gmps6xcjek5hnwg2vs9k9x304d8egye. Information on the source of this data is included in the "Updated Data Sources.docx" file.
*The first portion of the code reads the files and rasterizes the vector files. It uses the elevation raster as a reference. This can be adjusted if greater resolution is required.
*Rasterizing the vector data enables the code to be run much more quickly, and it is possible to run on a personal computer