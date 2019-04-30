## Function
[MRIQC](https://github.com/poldracklab/mriqc), from the Poldrack lab, does Automated Quality Control (QC) and generates visual reports for Quality Assessment (QA) of structural (T1w, T2w) and functional MRI. [MRIQC documentation here](https://mriqc.readthedocs.io/en/stable/)
### Input
* BIDS-formatted data set
*
### Output
* Creates an interactive .html file for each scan. Ratings for the scan can be entered on the .html file.
* Creates a copy of the BIDS file (with anat and func folders) in the mriqc folder.
* Adds crash logs in the "mriqc/logs" directory to help diagnose problems.
### Usage
* Run this script _after_ data is in BIDS format.
* Can also be run _after_ data has been preprocessed via fMRIPrep
### Lines to update
* In **submit_mriqc.sh**, update with your subject IDS (line 4) and the index of these subject IDs (line 7)
* Update the path to the **mriqc.sh** script for your study (line 11; e.g. "/mnt/munin3/${EXPERIMENT}/Scripts/cluster_mriqc/mriqc.sh")
### Notes
* Jaime's ratings scripts???