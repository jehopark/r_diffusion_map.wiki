# Login to Stampede2

## via XSEDE login node

1. Login to XSEDE

    [local]$ ssh username@login.xsede.org

Note: XSEDE added another layer for authentication. So besides your password for XSEDE, you need to set up MFA (Multi-Factor Authentication) with Duo. Please follow the instructions at <https://portal.xsede.org/mfa>

2. Once you logged in to login.xsede.org, then 

    [username@ssohub ~]$ gsissh stampede2

## ssh to Stampede2 directly

(This might need extra steps to set up/change Stampede2 local password. To do so, please submit an XSEDE support ticket via <https://portal.xsede.org/help-desk>)

    [local]$ ssh username@stampede2.tacc.utexas.edu`

Note: you need TACC's multi-Factor authentication already set up.

#  Running an R job

## 1. Create a batch script for running an R job (serial)

The following is an example running an R script named "myRjob.batch" (just an arbitrary name including the file extension) :

    #SBATCH -J myRjob           # Job name (change this)
    #SBATCH -o myRjob.o%j       # Name of stdout output file (change this)
    #SBATCH -e myRjob.e%j       # Name of stderr error file (change this)
    #SBATCH -p normal           # Queue (partition) name (don't change)
    #SBATCH -N 1                # Total # of nodes (don't change; must be 1 for serial)
    #SBATCH -n 1                # Total # of mpi tasks (don't change; should be 1 for serial)
    #SBATCH -t 01:30:00         # Run time (hh:mm:ss) (change this)
    #SBATCH --mail-user=jepark@hmc.edu # Email address (change this)
    #SBATCH --mail-type=all     # Send email at begin and end of job (don't change)
    #SBATCH -A TG-TRA120022     # Allocation name (don't change; req'd if you have more than 1)
    
    # Other commands must follow all #SBATCH directives...
    module load Rstats          # Load R environment
    cd $WORK                    # Change directory to $WORK where my R script and data are
    pwd                         # Just to have the info in the output file
    date                        # Ditto
    
    # Launch serial code...
    Rscript mainScript-only2.R  # Change mainScript-only2.R to your R script
    
Note: To find out where my $WORK space is, try `echo $WORK` from your Stampede2 prompt

## 2. Submit the batch script

To submit the job, use sbatch command:

    login3.stampede2(4)$ sbatch myRjob.batch

## 3. Is my job running?

To see your job status, use squeue command:

    login3.stampede2(5)$ squeue -u username

If it says R in the ST (status) column, that means it's running. 

If it says PD, it means pending (i.e., it's waiting on the queue)

# More information?

## Stampede2 Multi-Factor Authentication

<https://portal.tacc.utexas.edu/tutorials/multifactor-authentication>

## Stampede2 user guide

<https://portal.tacc.utexas.edu/user-guides/stampede2>