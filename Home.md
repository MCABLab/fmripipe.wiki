Welcome to the fmripipe wiki! Here we document current lab practices for preprocessing fMRI data.
Initial notes and scripts were prepared by [Jaime Castrellon](https://github.com/jcastrel) and repository was created based on his work by [Kendra Seaman](https://github.com/klsea).

## Preprocessing Pipeline steps:
1. [Convert](https://github.com/MCABLab/fmripipe/wiki/bids-conversion) raw files into BIDS format.
     * Don't for get to run [pydeface](https://github.com/poldracklab/pydeface) to anonymize your data.
2. Run [MRIQC](https://github.com/MCABLab/fmripipe/wiki/MRIQC) (**mriqc.sh** and **submit_mriqc.sh**).
3. Run [fMRIPrep](https://github.com/MCABLab/fmripipe/wiki/fmriprep) with freesurfer (**fmriprep_with_fs.sh** and **submit_fmriprep_with_fs.sh**) or without freesurfer (**fmriprep.sh** and **submit_fmriprep.sh**).
4. Run [denoiser](https://github.com/MCABLab/fmripipe/wiki/denoiser) (**denoise.sh** and **denoise_single.sh**).
5. [Mask brain data](https://github.com/MCABLab/fmripipe/wiki/brain-mask) (**mask_preproc_data.sh**).

## Requirements:
* Access to the [BIAC Cluster](https://wiki.biac.duke.edu/biac:cluster)
* Python 3.xx
* [denoiser](https://github.com/arielletambini/denoiser)
* [pydeface](https://github.com/poldracklab/pydeface)
* [dcm2nii (C++)](https://www.nitrc.org/projects/dcm2nii/) or dicm2nii (Matlab) 