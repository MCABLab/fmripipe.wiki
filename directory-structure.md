MCAB Lab Directories on the BIAC Server should be setup in a consistent manner. This will facilitate scripting.
```
Samanez-Larkin
|_____<project_name.01>
	  |_____Analysis
	  |   	  |_____FSL_models
	  |       	      	  |_____<fsl_model_name>
	  |
	  |_____Control
	  |
	  |_____Data
	  |          |_____Behavioral_Data
	  |	  |	  |_____Behavior
	  |	  |	  |_____fMRI
	  |	  |	  	  |_____<task_name>
	  |	  |		  	  |_____events
	  |	  |_____MRI_Data
	  |	  	  |_____bids
	  |		  |	  |_____sub-<subid>
	  |	  	  |_____denoise
	  |		  |	  |_____denoiser
	  |		  |	  |_____sub-<subid>
	  |	  	  |_____derivatives
	  |	  	  |	   |_____fmriprep
	  |	  	  |	   |_____mriqc
	  |	  	  |	   |_____<etc. bids_preproc>
  |	  	  |_____raw
  |
	  |_____Graphics
	  |
	  |_____Notes
	  |	  |_____acquisition_protocol
	  |
	  |_____Scripts
		  |_____bids_prep_scripts
		  |	  |_____02_bidsStructure.sh
		  |	  |_____03_bidsRename.sh
		  |	  |_____04_run_pydeface.sh
		  |	  |_____05_cleanup.sh
		  |	  |_____bidsRename.py
		  |	  |_____fix_phase_encoding_direction.py
		  |	  |_____pydeface
		  |_____bids_to_fsl_events
		  |	  |_____BIDSto3col.sh
		  |	  |_____makeEVs_single.sh
		  |	  |_____makeEVs.sh
		  |_____cluster_fmriprep
		  |_____cluster_fsl
		  |_____dicom_conversion
		  |_____FSL_templates
		  |_____mask_preproc_data
		  |_____tasks

	  |_____Stimuli
```