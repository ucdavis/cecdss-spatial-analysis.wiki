# Processing one year of pixel data

Our goal here is to take the raw F3 *.tif data files and process them into standardized pixels grouped into regular clusters.  This data is all overlaid with additional info like elevation, fire hazard zones, land ownership, etc.  The output is one CSV file per county.

## Step 1: Download F3 data

Download one year of F3 data, which should consist of 60 *.tif files covering each aspect of biomass we track, ex: `VMSG_15`.  Put them in a directory called `BiomassRasters`.

## Step 2: Download supporting files

Download all overlay rasters, the cluster raster, and the county projection shapefile and put them in your working directory.

## Step 3: Re-project F3 data

Can be run later, but I prefer to re-project the F3 data up-front since it only needs to be done once.  Run `ProjectionBatch.r`, which just takes all *.tif files in the `BiomassRasters` directory and converts the projection and places the resulting files in the working directory.

```
#!/bin/bash -l

# setting name of job
#SBATCH --job-name=spatialProjection

# setting home directory
#SBATCH -D /home/postit/ClusterAnalysis

# standard out and Standard Error output files with the job number in the name.
#SBATCH -o slurm-spatial-projection-%j.output
#SBATCH -e slurm-spatial-projection-%j.output

# setting medium priority
#SBATCH -p med2

# Ask for enough memory to hold our rasters
#SBATCH --mem 100G

# Run single task (share mem) on multiple CPUs
#SBATCH --ntasks 1
#SBATCH --cpus-per-task 65

# setting the max time
#SBATCH -t 8:01:00

# now running the actual script!

# load R
module load R/3.6.3

srun Rscript /home/postit/ClusterAnalysis/ProjectionBatch.r
```

## Step 4: Get county info

Run `CreateCountiesCsv.r` to create a file `counties.txt` which has one line for each county. Can be skipped if in certain environments (local, or on a single large machine).  Useful if running multiple parallel jobs on an HPC cluster.

## Step 5: Run main script

Now we have all files prepared and are ready to start the bulk of processing.  Run `sh process-counties-runner.sh` which will read in the previously created `counties.txt` file and kick off one `sbatch` job for each county.  This job will run the main `CountiesAnalysis.r` script for a given county, placing the final result in to the working directory when finished.

### process-counties-runner.sh
```
#!/bin/bash -l

INPUT=/home/postit/ClusterAnalysis/counties.txt

OLDIFS=$IFS
IFS=','
[ ! -f $INPUT ] && { echo "$INPUT file not found"; exit 99; }

while IFS=, read -r name
do
    echo "$name"

    export COUNTY_NAME=$name

    sbatch process-counties-processor.sh
done < $INPUT

IFS=$OLDIFS
```

### process-counties-processor.sh
```
#!/bin/bash -l

INPUT=/home/postit/ClusterAnalysis/counties.txt

OLDIFS=$IFS
IFS=','
[ ! -f $INPUT ] && { echo "$INPUT file not found"; exit 99; }

while IFS=, read -r name
do
    echo "$name"

    export COUNTY_NAME=$name

    sbatch process-counties-processor.sh
done < $INPUT

IFS=$OLDIFS
postit@farm:~/ClusterAnalysis$ cat process-counties-processor.sh 
#!/bin/bash -l

# setting name of job
#SBATCH --job-name=spatialAnalysis

# setting home directory
#SBATCH -D /home/postit/ClusterAnalysis

# standard out and Standard Error output files with the job number in the name.
#SBATCH -o slurm-spatial-analysis-%j.output
#SBATCH -e slurm-spatial-analysis-%j.output

# setting medium priority
#SBATCH -p med2

# Ask for enough memory to hold our rasters
#SBATCH --mem 32G

# setting the max time
#SBATCH -t 02:01:00

# load R
module load R/3.6.3

# now for our actual job!

# TODO: migrate to scratch 

# Set your variables

srun Rscript /home/postit/ClusterAnalysis/CountyAnalysis.r
```

TODO 4/7:
Update R script to read from env variables for county name
Write process counties job runner
Use scratch directory instead of temp?