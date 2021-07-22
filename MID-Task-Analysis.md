MID Task Analysis
Setting Up
1. Copy the MID data to your workspace

``cp –R /work/mindlab/Projects/mci/mci_spm_mid/ /scratch/<yourusername>``

2. Open the Matlab interactive app on discovery.

3. Add and Save spm12 and conn path.

``addpath /work/mindlab/Matlab_Programs/spm12``

``savepath()``

``addpath /work/mindlab/Matlab_Programs/conn``

``savepath()``

4. Open SPM by typing the following into the Matlab terminal

``spm fmri``

Starting the Analysis on SPM
1. On the SPM Gui on Matlab, click the button that says "Specify 2nd level"

2. In the batch, click the "file" tab and select the "load batch" option

3. Load the batch titled "2ndlevel_batch_template.mat" from ``/scratch/<yourusername>/mci_spm_mid/``

4. On the first page of the batch template (Factorial design specification), set the output directory (just labeled as "Directory" on the batch. The path will be:
``/scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21/Pre_main_effect_N21/<foldername>``
``/scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21/Post_main_effect_N19/<foldername>``

5. Under, "Scans" on the Factorial design specification, select con_000X.nii file for each participant. Below are the different factors and their corresponding con images.

con_0001.nii = negative

con_0002.nii = zero

con_0003.nii = positive

con_0004.nii = valence-nonvalence

con_0005.nii = nonvalence-valence

Please make sure you use the following participant order:

FKEE

JSCH

LGEN

GHER

LDIR

JPRE

CWEI

MBLO

EROS

TCIE

GCAS

DFAI

JKAY

DCAT

LOLE

SCAE

EHER

LJAC

ASHA

GSHA

AEHR

*If there are any participants missing (this will most likely be true for the post intervention condition), just skip that participant and move on to the next. Also please note that the sub-0XX numbers will not match pre and post, but the subject code FLASX should match.* 

6. After con files have been selected (there should be 21 for pre and 19 for post (as of August 2021)), go to the last page on the batch editor "Contrast manager", change the name to whichever contrast you are running. So if you are running pre-intervention negative data (con_0001.nii), you would type "Negative Pre-Intervention" under "Name".

7. When all of these steps are completed, press the green run button at the top of the batch. 

8. Please save the batch you used in the same folder you saved the data. 

Visualizing the brains
1. /scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21/Figures/