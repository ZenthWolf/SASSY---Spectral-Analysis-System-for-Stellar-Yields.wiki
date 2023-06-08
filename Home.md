Welcome to the SASSY (Spectral Analysis System for Stellar Yields) wiki!

SASSY is a Neural Net for classifying stars into stellar classes from spectra data, based on the Sloan Digital Sky Survery (SDSS) data.

This a heavy-handed approach to stellar classification for the sake of investigating the utility and limitations of neural network processing.

# Characterization and Issue Reports

## [[OB-Type Pollution]]
Facing saturation of validation accuracy, problems within the data were found to be a limiting factor. Specifically, the designation of "OB-type" stars which do not seem to fit in either O- or B-type, resulting in poor definition between these labels.

## [[Subclass Analysis]]
An examination of SASSY's success with different subclasses present in the data. The distribution of subclasses also characterizes deficiencies present in the current data set that are likely at fault for the performance saturation of about 85% accuracy.

## [[Hyper Parameter Characterization]]
**Ongoing.** Evaluating the sensitivity to hyperparameters of SASSY. Examining whole data set as well as stellar-class breakdown.

# Acknowledgement

This project relies on data accessed from the Sloan Digital Sky Survey (SDSS). See https://www.sdss.org/ for more information.

Astroquery ( https://github.com/astropy/astroquery ) was relied upon in order to manage contact with SDSS.

Tensorflow ( https://www.tensorflow.org/ ) is thanked for doing much of the heavy lifting on the computation side for neuralnet processing.