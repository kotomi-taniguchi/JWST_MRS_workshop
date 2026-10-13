# JWST_Data_Reduction_Workshop
This repository is created for JWST data reduction workshop in December 2026. 
Jupyter notebook (python 3.12, jwst pipeline 3.0.0) is necessary.
The dataset was obtained 2022 July 8th (PI; Ryan M. Lau). 

If you download from the MAST data archive (https://mast.stsci.edu/search/ui/#/jwst) and the following files are included, please remove them from the uncal folder;
  * jw01349002001_*.fits (They are PSF reference star files)
  * jw01349001001_02101_00001_mirimage_uncal.fits (This is an image file)
  * 
The uncalibrated dataset, which has already been prepared for pipeline running, can be downloaded from the following Dropbox link:　https://www.dropbox.com/scl/fi/pvu79n1kf4jqpf2g1n0e6/uncal.zip?rlkey=oxvvp28y1u086pott4akdni0z&dl=0

"JWPipeNB-MIRI-MRS_WR140_tutorial.ipynb" provides code, including pipeline running.

The original pipeline is available from https://jwst-docs.stsci.edu/jwst-science-calibration-pipeline/jwst-pipeline-notebooks#gsc.tab=0
