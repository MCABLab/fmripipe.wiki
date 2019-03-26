We currently do not have a lab best-practice for converting raw data into BIDS format. Several of us have written code to convert specific data sets, but nothing general has been developed yet.

Latest dcm2niix version appears to have a flag for BIDS conversion - https://www.nitrc.org/plugins/mwiki/index.php/dcm2nii:MainPage#Download

Don't forget to deface your data - 
https://github.com/poldracklab/pydeface

## Options to try:
* [Dartmouth code](https://github.com/nipy/heudiconv/blob/master/heudiconv/heuristics/reproin.py)
* [Kendra's code](https://github.com/klsea/DICOM2BIDS)
* [Jaime's code](https://github.com/jcastrel/bids_prep_scripts)
* ?? Mikella ??

## Notes on event files:
* Make sure timing is in seconds 