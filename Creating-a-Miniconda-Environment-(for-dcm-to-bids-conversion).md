The following instructions are to be able to run the makebids_withfacenam_discovery.sh script. These steps only need to be completed once.

1. Install miniconda using these instruction. You should only need to follow steps 1-9. **Make sure you are in your /home/<yourusername> folder to run this.** https://rc-docs.northeastern.edu/en/latest/software/conda.html#working-with-a-miniconda-environment

2. Run the following commands in terminal one at a time (after completing step 1). This adds channels to conda.

``conda config --add channels conda-forge``

``conda config --add channels defaults``

``conda config --add channels bioconda``


3. Create and activate an environment to run the analysis analysis.

``conda create --name my_dcm2bids_env``

``conda activate my_dcm2bids_env``

**(``conda activate my_dcm2bids_env`` should be run each time you want to run the tool).**


4. Install dcm2bids, dcm2niix, and numpy

``conda install -c conda-forge dcm2bids``

``conda install -c conda-forge dcm2niix``

``conda install numpy``