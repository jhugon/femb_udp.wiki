#FEMB Test Stand Software Page

This page documents plans for the FEMB test stand software.

##Planned repositories:

- femb_c: Repo for C code to readout the hardware
- femb_python: Repo for essential core python validation code
- femb_python_test: Repo for other python code for testing
- femb_labview: Repo for LabView DAQ

Make python repositories proper python packages and upload releases to PyPI, to make sure we know what version of the software was used for a test.

##Brian's task list

1. list a few simple “strawman” measurements that can be done with the current test setups to develop the database interface (basic noise or FE-ASIC gain measurements are obvious examples)

1. define how the measurement is performed ie data collected by python scripts called from the command line or GUI, an artDAQ module, the LabView DAQ etc

1. implement, commit and document the measurement method (using user or DUNE git accounts, PyPI if desired)

1. define the interface between the test stand measurement process and database, using SQLalchemy seems the popular choice

1. define a placeholder database schema, post somewhere public for comment

1. create the actual databases: I'd suggest making it easy to have local “test” databases for each test stand while setting up a more official database server at BNL/Fermilab, ideally the interface would look the same for the person running the test stand. *Brett: Easily use a SQLite file for local testing. Just changed DB URL to production server when time comes*

##Database variables

- For each FEMB, ADC ASIC, and FE ASIC: serial number, revision number
- For each ADC ASIC channel test: linear fit values, chi^2 value for fit, pedestal value, temperature of test?, date time of test?, python package versions for test?
- For each FE ASIC channel test: gain setting, peaking time setting, collection/non-collection mode flag, AC/DC coupling flag, temperature of test?, date time of test?, measured gain, RMS noise, python package versions for test?
- For each FEMB: ADC ASICs and FE ASICs populated on the board

##For Remote Operation of Test Stands

Put entries in the elog if you want to power things on/off remotely:

http://dbweb5.fnal.gov:8080/ECL/sbnd/E/index

ADC test stand machine: 130.199.21.232