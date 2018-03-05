## Installation

This module requires IRAF, as well as all of the listed python modules to be installed. (PyRAF, scipy, numpy, astropy, and astroquery). The code will also expect there to be a wavelength calibration file to convert echelle orders to units of wavelength. A tool called _wavelength_calibration.ipynb_ is included to calibrate an emission lamp spectrum by hand.

## Description

This module extracts a 1D spectrum from echelle CCD data. It will auto-detect which files are which from a raw data directory. the keywords in the .fits files that it looks for have been selected for the McDonald Observatory, but can be adapted to suit whatever header keywords are used to distinguish object data and calibrations files. An example data set of Vega from the McDonald Observatory is included for testing purposes.

## Procedure

Step 1) After pulling from github, run _python HotSAP_CCD_reduction.py_ (better if run in ipython for debugging)

Step 2) Answer yes to making calibrations and no to everything else.

Step 3) Make a wavelength calibration file using the tool _wavelength_calibration.ipynb_ An example is included in the calibrations directory.

Step 4) Re-run _HotSAP_CCD_reduction.py_ and answer questions for running reduction on raw object files. "Beast" mode is for ignoring all input and running on all available data.