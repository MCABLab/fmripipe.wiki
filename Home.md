Welcome to the fmripipe wiki! Here we document current lab practices for processing fMRI data.

**Pipeline overview:**
1. Convert raw files into BIDS format.
2. Run MRIQC (**mriqc.sh** and **submit_mriqc.sh**).
3. Run fMRIPrep with freesurfer (**fmriprep_with_fs.sh** and **submit_fmriprep_with_fs.sh**) or without freesurfer (**fmriprep.sh** and **submit_fmriprep.sh**).
4. Run denoiser (**denoise.sh** and **denoise_single.sh**).
5. Mask brain data (** mask_preproc_data.sh**).

