## Function
[fMRIPrep](https://github.com/poldracklab/fmriprep) is a Poldrack lab pipeline for preprocessing of fMRI data in BIDS format.
### Input
* BIDS-formatted data set
### Output
* Creates an .html file for each subject highlighting the preprocessing changes.
* Creates a new directory for each participant containing various sub-directories:
     * anat - various segmentations and masks useful later stages of processing and analysis
     * figures - figures for html file?
     * func - preprocessed data and confounds file for later stages of processing
     * log - crash logs to help diagnose problems.
### Usage
* Run this script _after_ data is in BIDS format. 
### Lines to update
* In **submit_fmriprep**, update with your subject IDs (line 4) and the index of these subject IDs (line 6). 
* You _may_ need to add the absolute path to the **fmriprep.sh** file for your study (line 11; e.g. "/mnt/munin3/$EXPERIMENT/Scripts/cluster_fmriprep/fmriprep.sh" instead of "fmriprep.sh")
### Notes
* fMRIPrep throws an error if you've got more than one T1w scan in a session. 
* If you need to rerun a participant, make sure to delete their working directory (e.g. **fmriprep_wf/single_subject_001_wf**) in your work directory (set in line 75 of **fmriprep.sh**).