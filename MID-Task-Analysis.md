MID Task Analysis
Setting Up
1. Copy the MID data to your scratch workspace

``cp –R /work/mindlab/Projects/mci/mci_spm_mid/ /scratch/<yourusername>``

``chmod -R 770 /scratch/<yourusername>``

2. Open the Matlab interactive app on discovery.

3. Add and Save spm12 and conn path.

``addpath /work/mindlab/Matlab_Programs/spm12``

``savepath()``

``addpath /work/mindlab/Matlab_Programs/conn``

``savepath()``

4. Open SPM by typing the following into the Matlab terminal

``spm fmri``



SPM Analysis for One Samples T-tests

1. On the SPM Gui on Matlab, click the button that says "Specify 2nd level"

2. In the batch, click the "file" tab and select the "load batch" option

3. Load the batch titled "2ndlevel_batch_template.mat" from ``/scratch/<yourusername>/mci_spm_mid/``

4. On the first page of the batch template (Factorial design specification), set the output directory (just labeled as "Directory" on the batch. The path will be:

``/scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21/Pre_main_effect_N19/<foldername>``

``/scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21/Post_main_effect_N17/<foldername>``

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

*If there are any participants missing (this will most likely be true for the post intervention condition), just skip that participant and move on to the next. Also please note that the sub-0XX numbers will not match pre and post, but the subject code FLASX should match. SEE THE README FOR ADDITIONAL DETAILS.* 

6. After con_000X.nii files have been selected (there should be 19 for pre and 17 for post), go to the last page on the batch editor "Contrast manager", change the name to whichever contrast you are running. So if you are running pre-intervention negative data (con_0001.nii), you would type "Negative Pre-Intervention" under "Name".

7. When all of these steps are completed, press the green run button at the top of the batch. 

8. Please save the batch you used in the same folder you saved the data. 

Data visualization and figure creation through conn

We will be using "conn_display" to visualize and create our figures. These commands will be run on the matlab terminal. 

1. In the matlab terminal, type:

``conn_display('/scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21/Pre_main_effect_N19/<foldername>/SPM.mat')``

``conn_display('/scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21/Post_main_effect_N17/<foldername>/SPM.mat')``

This will open a pop-up window. 

2. In the top center of the window, there is a dropdown menu that says "standard settings for cluster...". Click on that and select the option that says "user defined (advanced Family-Wise Error control settings)". Type 0.001 for the cluster and voxel threshold settings. p correction for voxel should be "p-FDR corrected". p correction for cluster should be "cluster size p-FDR corrected".

3. Under "Display&Print", click on the button on the top left (Surface Display).

4. Select the following options from the dropdown menus: 

Surfaces > Brain surface > Inflated WM

Effects > white background

5. Save the figures to ``/scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21/Figures/`` by selecting

Print > 4-view row

6. Lastly, use rsync to get the data back into the /work/mindlab space.

``chmod -R 770 /scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21``

``rsync -rltpDvu /scratch/<yourusername>/mci_spm_mid/2ndlevel/n=21 /work/mindlab/Projects/mci/mci_spm_mid/2ndlevel/``