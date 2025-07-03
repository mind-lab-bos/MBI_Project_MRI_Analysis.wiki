If you plan to use fmriprep to preprocess MRI data, do the following Dicom to Bids steps instead of the previous page! 

### Dicom to Bids on Discovery VERSION 1 (for single subject)

**1. Check all the files in the folder you just synced to your scratch, according to the following:**

  - The folder name should be consistent with this format **Mcimbi_240410Bfit1** (Capitalize the first letter of the subject's abbreviation and lowercase the other letters)

  - Check `anat` file.
    - Delete all files containing `anat` **EXCEPT** the following:``anatT1w_acqmprageNav4e_RMS_XX``

    - There will be 2 ``anatT1w_acqmprageNav4e_RMS_XX`` left. Delete the ``anatT1w_acqmprageNav4e_RMS_XX``that has the last 2 digits greater than the other one.

  - Check `fmap` file. 

    - It should have 6 fmap files containing `fmap` in their filenames: 

      - 2 fmap_run01: fmap_run01_dirAP, fmap_run01_dirPA,

      - 2 fmap_run02: fmap_run02_dirAP, fmap_run02_dirPA,

      - 2 fmap_run03: fmap_run03_dirAP, fmap_run03_dirPA.

    - If the number of `fmap` files exceeds 6, you should delete the duplicates, the principle of deleting:

      - The digits at the end of each filename indicate the sequence of scan for each file,

      - `fmap_run01_dirAP` and `fmap_run01_dirPA` should be before `func_taskrest_run01_dirPA_SBRef` (one correct example: `fmap_run01_dirAP_5`, `fmap_run01_dirPA_6`, `func_taskrest_run01_dirPA_SBRef_7`); 

      - `fmap_run02_dirAP` and `fmap_run02_dirPA` should be before `func_taskfacename_run01_dirPA_SBRef`;  

      - `fmap_run03_dirAP` and `fmap_run03_dirPA` should be before `dwi_acqcmrr64dir2X2X2_SBRef`. 

    - Then you can decide which duplicates should be deleted according to their sequence number.

  - Check `func` file. Make sure there is no duplicate `func` file. If files have filenames that are only different from the sequence number (digits at the end of the filename), it means duplicates. Remain the file with a greater sequence number and delete other duplicates.

**2. Run dcm2bids.**

  - Find file `/work/mindlab/NUBIC/MCI_Study/dcm2bids/BIDS/dcm2bids_slurm.sh`, change line 29 to your folder path with the dicom file, then save. 

  - Open a terminal on discovery and run the following:

      `sbatch /work/mindlab/NUBIC/MCI_Study/dcm2bids/BIDS/dcm2bids_slurm.sh`

  - Add information about the participant's ID, sex, age, and group (control, MCI, AD, etc.) to the `/work/mindlab/NUBIC/MCI_Study/dcm2bids/BIDS/participant.tsv` (enter sub-000 for `previous_label` column, Type `Tab` to create space between columns, **DO NOT** type `space`).

**3. Run script `update_intendedfor.py` to clean `bids:sub-xxxxx/`**

    srun --partition=short --nodes=1 --cpus-per-task=1 --pty /bin/bash

    module load anaconda3/2022.05

    python update_intendedfor.py

  - Check the json file after running it. Make sure the end of all json file don't contain `bids:sub-xxxxx/`as prefix, here is an example of the revised version : `"IntendedFor": "ses-1/func/sub-240410Bfit_ses-1_task-rest_bold.nii.gz"`

  - Exit the compute node using `exit`

### Run fmriprep

    sbatch /work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/fmriprep_run_singlesub.sh

  - Revise file path in line 17 when essential


### Dicom to Bids on Discovery VERSION 2 (run multiple subjects at a time)

**1. Check folder name. The folder name should be consistent with this format `Mcimbi_240410Bfit1` (Capitalize the first letter of the subject's abbreviation and lowercase the other letters)**

**2. Create a job on Discovery and activate conda environment**

    srun --pty /bin/bash
    module load anaconda3/2022.05

**3. run `check_fmap.py` to find which subjects have duplicate `fmap` files, and delete duplicates manually according to the outputs/log file. (revise lines 4 and 30 in `check_fmap.py` to match your own directory)**

    python3 /work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/code/check_fmap.py

**4. run `clean_anat.py` to remove duplicate `anat` files (revise line 6 and line 8 in `clean_anat.py` to match your own directory).**

    python3 /work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/code/clean_anat.py

**5. run `check_restfunc.py`, `check_facenamefunc.py`, `check_musbidfunc.py`, and delete duplicates manually according to the outputs/log file. (revise lines 4 and 30 in all three file in the following)**

    python3 /work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/code/check_restfunc.py
    python3 /work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/code/check_facenamefunc.py
    python3 /work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/code/check_musbidfunc.py

Please record which MRI files you deleted/renamed in this doc: `/work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/code/delete_revise_log.txt`

**6. change `wang.jinyu2` in line 29 of `/work/mindlab/NUBIC/MCI_Study/dcm2bids/BIDS/dcm2bids_slurm.sh` to your own username; revise line 5, array=0-<number of participants you want to run at a time - 1>; then run the following and wait until it completed:**

    sbatch /work/mindlab/NUBIC/MCI_Study/dcm2bids/BIDS/dcm2bids_slurm_corinna.sh

  - Add information about the participant's ID, sex, age, and group (control, MCI, AD, etc.) to the `/work/mindlab/NUBIC/MCI_Study/dcm2bids/BIDS/participant.tsv` (enter sub-000 for `previous_label` column, Type `Tab` to create space between columns, **DO NOT** type `space`).

**7. Run script `update_intendedfor.py` to clean `bids:sub-xxxxx/`:**

    python3 /work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/code/update_intendedfor.py

  - Check the json file after running it. Make sure the end of all json file don't contain `bids:sub-xxxxx/`as prefix, here is an example of the revised version : `"IntendedFor": "ses-1/func/sub-240410Bfit_ses-1_task-rest_bold.nii.gz"`

**8. run fmriprep (revise line 9, `array=0-<number of participants you want to run at a time - 1>`, if run one participant only, set `array=0`):**

  - For pre-intervention data (subject ID ends with 1), run (add participant ID to line 46)
```   
cd /work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/code
sbatch fmriprep_run_parallel_pre_corinna.sh
```
  - For post-intervention data (subject ID ends with 3), run (add participant ID to line 46)
```
cd /work/mindlab/Projects/GammaMBI/MRI/fmriprep_preproc/code
sbatch fmriprep_run_parallel_post_corinna.sh
```

**Note.** Do not run `fmriprep_run_parallel_pre.sh` and `fmriprep_run_parallel_post.sh` on one person at the same time, this will cause error!

You may reference [this video](https://www.youtube.com/watch?v=fQHEKSzFKDc&list=PLIQIswOrUH6_szyxn9Fy-2cxd3vjlklde&index=3) to check if the output looks correct!
