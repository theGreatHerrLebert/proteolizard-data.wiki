# General
LC-IMS-MS/MS datasets consist of 4D datapoints, timsTOF data being no exception. Here, every raw-datapoint can be expressed as quadruple of the form <rt, im, mz, i>, holding retention-time from the LC separation, ion-mobility from the drift gas separation, e.g. trapped-ion-mobility-separation (TIMS), mass-to-charge and intensity from the mass spectrometer, e.g. time-of-flight (TOF). One could also say that an intensity value is measured for analytes along three different axes of separation. Since the resolution of a given experiment is finite and depending on the type of device used and the hardware parameter settings, it is also possible to index intensities which can be beneficial for both storage and in-memory representation. In fact, the intensity values are stored in the TDF file that way, and functions are used on data-load to translate them back to values with physical meaning. The mappings look as follows, where all indices are `integers` representing a value that is given as `float`:

frameId -> retention time in seconds
scanId -> inverse ion-mobility 1/K0
tofId -> mass-to-charge ratio of the ion

Depending on the aquisition scheme used, e.g. [DDA-PASEF](), [DIA-PASEF](), [MIDIA](), datapoints will also be linked to additional information like fragmentation being applied or quadrupole m/z filter settings.
# Basic usage
