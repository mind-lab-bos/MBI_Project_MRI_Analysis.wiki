##  Move files to Scratch
copy new participant data from NUBIC folder into your scratch workspace.

upload `MBI_Gamma_Generate_Batch.m`, `MBI_Gamma_Batch_submit.sh`, and `MBI_GAMMA_CONN_Submit.m` to your scratch workspace.

**Important:** Edit file path in first line of `MBI_GAMMA_CONN_Submit.m` to match the path to your scratch workspace.

## Run Preprocessing Batch
SSH into your scratch workspace.

type following code into command line: `sbatch MBI_Gamma_Batch_submit.sh`

use `scontrol show jobid -d (job number)` to check on job status, or check matching output in your scratch workspace.

## Update Project folder in work/mindlab

after ensuring the updated project output is correct, update the main project folder using the following command:

`Rsync -R MBI_Gamma_Conn /work/mindlab/Projects/GammaMBI/`