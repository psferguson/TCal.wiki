# New Calibration scans with short pass filters
These scans will recalibrate the response curve of the CCD at blue wavelengths using short pass filters

The filters we are going to use are:
* 400nm  Short pass (scan from 350-410)
* 425nm  Short pass (scan from 375-335)
* 450nm  Short pass (scan from 400-460)

I think we want to have a 5nm bandpass (exit slit set to 1.2mm) and a stepsize of 2nm, exptime of 30s. Will want 3-5 good scans per filter, may have to redo the rest of the bandpass as well. 

Lets keep track of the scans in the following document [link](https://docs.google.com/spreadsheets/d/1GZRlIysfGFznW5RsRAFnUrKwIs6gaHYkLCmU7L-AqkU/edit?usp=sharing)

no=not done
maybe= scan run needs to be validated
yes= complete

# Calibration scan checklist
## Before starting scan
In dark room:
* Turn on power strip
* Turn on photodiode (power button again after on to turn off blacklight)
* Turn on spectrometer
* make sure photodiode and camera are uncovered. 

On computer:
* Remote in to rast
* on desktop go to TCal folder then Labview code
* open automated scan1.0 and the moco files using labview

On moco gui 
* Initialize the Monocromator and go to scan start wavelength
on automated scan gui
* choose override an take image NOT two cameras
* set scan name
* scan range
* step size
* filter position
* integration time 
