The GODDESS DAQ is a set of libraries and tools developed specifically to analyse data recorded with the GODDESS experimental setup which consists of the coupling of the Gammasphere gamma-array and the Oak Ridge Rutgers University Barrel Array (ORRUBA).

Experiments conducted using such experimental setup involve different acquisition system (DAQs). The data recorded by each DAQs need to be merged eventually to be able to perform the final analysis. Each physical event is recorded by each DAQ in a separate file and a timestamp is associated to each of these events.

# GODDESS_DAQ analysis suite contents:
- [A program to merge the data](https://github.com/zupalex/goddess_daq/wiki/Merging-data-with-goddess_Daq) from Gammasphere and ORRUBA into a single binary file where the events are sorted by increasing value of timestamp.
- [A program to sort the data ](https://github.com/zupalex/goddess_daq/wiki/Sorting-data-with-goddess_daq) the data into ROOT trees, effectively allowing the user to transform an unreadable binary file into a human-readable data tree structure.
- [Tools using the ROOT libraries](https://github.com/zupalex/goddess_daq/wiki/Calibration-tools-for-detectors-with-resistive-strips) to make the calibration process of the detectors more streamlined.

#### More informations:
- [ORRUBA](https://www.phy.anl.gov/atlas/workshop14/eq/GODDESS.pdf)
- [Gammasphere](https://www.phy.anl.gov/gammasphere/)
