# Sample-up-the-ramp datacube processing
In this section, we shall go through the process of converting the raw readout SUTR datacube to a processed and cleaned datacube. ie, all the data clean-up processes before the final count rate (slope) calculation.

As far as possible, the corrections are to be applied in the reverse order in which different systematics gets applied to the data inside the HxRG readout system. Starting inside the photodiode, all the way till the digitization of the analogue signal.

Following are the order of correction sequence in HxRGproc
1. Header or Data array clean-up
2. Bias noise correction
3. Non Linearity correction
4. Masking of saturated readouts
5. Cosmic Ray identification

## Header or Data array clean-up
In order to support multiple instruments, HxRGproc tries to standardize certain formatting of the data and headers on the fly here if the instrument's raw data already does not contain it. The scope of changes one can make to the datacube or headers is completely instrument specific. See `HxRGproc/reduction/instruments.py` for some examples.

## Bias noise correction
High frequency time variable random bias fluctuations is one of the biggest source of non-gaussian errors in HxRG data. We have developed and optimized various algorithms to correct these bias fluctuations in the datacube.
