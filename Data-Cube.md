## Ways to readout HxRG
One of the coolest aspect of HxRG detectors compared to optical CCDs is its ability to readout the voltages in each pixel non-destructively. This means one does not have to wait for an exposure to finish (like in optical CCDs), and can instead repeatedly read out the pixel voltages while an exposure is going on. This enables us to significantly average out the effective readout noise in each read. Conventionally there are various readout modes used by the astronomy community. Table below shows the common modes

| Readout mode  | Description| Advantages | Disadvantages |
|---------------|------------|------------|---------------|
| Correlated Double Sample (CDS) | Readout at beginning and end of an exposure  | <ul><li>Lowest data volume</li><li>Low CPU processing</li></ul>   | <ul><li>Effective readout noise = sqrt(2)*RN</li><li>No higher time cadence measurement of increasing counts</li></ul> | 
| Fowler sampling     | N readouts at the beginning and at the end of an exposure  | <ul><li>Low data volume</li><li> Effective readout noise ~ sqrt(2/N) </li></ul> | No higher time cadence measurement of increasing counts |
| sample-up-the-ramp | N continuous readouts from the beginning till end of the exposure | <ul><li> Least effective readout noise </li><li> High cadence measurement o increasing counts </li></ul> | <ul><li>Highest data volume</li><li>High CPU processing</li></ul> |

All the readout modes can be considered a subset of the sample-up-the-ramp (SUTR) datacube (depending on how many readouts you keep from the beginning and end of the SUTR exposure). 
Hence, unless there is a data storage constrain or CPU processing constrain, SUTR gives maximum measurements for the most precise data.

## Sample-up-the-ramp datacube
While HxRGproc can create CDS images using SUTR data, most of its capabilities are designed for SUTR readout datasets. Hence here we explain SUTR datacube in more detail. (In future we plan to support other readout modes as well)

While it is possible to reset all the pixels at once, it is not possible to readout all the pixels simultaneously. Depending on the hardware configuration, the number of readout channels determine how many pixels can be readout at once from different regions of the detector. Figure below shows a typical readout pattern on an HxRG detector
![Image of HxRG readout pattern](image_of_readout)

After the detector is reset (whether global or pixel by pixel), there is a time delay before the first readout of the voltage at any given pixel. The simplest SUTR dataset consists of uniform sampling of the pixel voltages at a fixed cadence. (The group readout modes which drops some frames form being readout between each group of readout is not currently fully supported by HxRGproc)  
Figure below shows the cartoon of simplest SUTR readout scheme of an arbitrary pixel.
![Image of SUTR readout scheme](image_of_SUTR)

This readout scheme produces a data product which has the dimensions MxMxN, when M is the number of pixels (2048 for H2RG and 4096 for H4RG), and N is the number of non-destructive readouts (NDRs) during the full exposure.

Depending on the instrument, this datacube can be written in different formats. HxRGproc's data loading functions are refactored out to support different file formats of the SUTR datacube. 

### How to add support to read new Instrument's file format

All instrument specific functions like the I/O are in the submodule `HxRGproc/reduction/instruments.py`

For each supported instrument there has to be an entry in the configuartion dictionary
`SupportedReadOutSoftware_for_slope`

Following is an example entry in this configuration dictionary for supporting the default Teledyne's Windows software file format
```
    'TeledyneWindows':{'RampFilenameString' : 'H2RG_R{0}_M', #Input filename structure with Ramp id substitution
                       'RampidRegexp' : 'H2RG_R(.+?)_M', # Regexp to extract unique Ramp id from filename
                       'HDR_NOUTPUTS' : 'NOUTPUTS', # Fits header for number of output channels
                       'HDR_INTTIME' : 'INTTIME', # Fits header for accumulated exposure time in each NDR
                       'filename_sort_func' : sort_filename_key_function_Teledyne,
                       'FixHeader_func': lambda hdr: hdr, # Optional function call to fix input raw header
                       'FixDataCube_func': lambda Dcube: Dcube, # Optional function call to fix input Data Cube
                       'estimate_NoNDR_Drop_G_func' : estimate_NoNDR_Drops_G_Teledyne,
                       'ExtraHeaderCalculations_func' : extra_header_calculations_Teledyne},
```

The code assumes there is one unique string or number in the filename which is common across all the multiple NDR files of the same SUTR exposure. This is called Ramp id.

Following are what each of the entry are for.
* `RampFilenameString`: (Eg: `'H2RG_R{0}_M'`)
      This is python format string to obtain the unique component of a SUTR dataset. Inside the code, the `{0}` in the string gets substituted by any string or number which uniquely identifies a set of SUTR frames belonging to one exposure (Eg: '001').
*  `'RampidRegexp`: (Eg: `'H2RG_R(.+?)_M'`)
      This is a regexp string to extract the unique Ramp id (mentioned in the step above) automatically from the filename.
