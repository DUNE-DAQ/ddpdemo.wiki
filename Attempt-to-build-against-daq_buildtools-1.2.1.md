This is a sort of log of the attempts made to build against the latest code base of the DAQ Suite/ (M.R. 4 Nov 2020)

# Log 
## First attempt
I tired first using Kurt's instructions from [here](https://github.com/DUNE-DAQ/ddpdemo/wiki/Notes-on-conversion-to-DAQ-Suite-v1.2.1) at the bottom, the latest marked 3 November 2020 and they didn't work from the checkout of the quick start. Probably pengfei moved the file and it's not available anymore. 

## second attempt
I will use the instruction marked as 01 November 2020, from the same page as attempt one. 
The building of the appfwk and cmdlib is ok, but it has to be noted that no code was generated: the generated code came with the github repository. 
Instead of cloning listrev, I'm cloning `ddpdemo`.
Installation of python dependencies seems ok, but there is a warning about upgrading `pip`. 
Installation of moo seems ok, with the previous warning.
checking out moo from Bret's repo seems ok. 

A this point I should have a full environment that is updated in terms of dependencies and I want to try to compile ddpdemo to see the errors I have in order to start fixing our CMakeFiles and code. 
I called for 
```bash
./build_daq_software.sh --install
```
And I got the output
```
The config+generate stage was skipped as CMakeCache.txt was already found in /user/mroda/MyStore/Software/DAQ/vUpdateDDP/build
This script believes you have 4 processors available on this system, and will use as many of them as it can
./build_daq_software.sh: line 161: unbuffer: command not found

There was a problem running "cmake --build ." from /user/mroda/MyStore/Software/DAQ/vUpdateDDP/build (i.e.,
CMake's build stage). Scroll up for
details or look at the build log via "more /user/mroda/MyStore/Software/DAQ/vUpdateDDP/log/build_attempt_Wed_4_Nov_12_17_58_GMT_2020.log". Exiting...
```
Because of that I tried a 
```bash
./build_daq_software.sh --clean
```
At this point the system did the clean but it also noticed that I don't have dependencies for `HighFive`.
So before installing against I change `setup_build_environment` according to [the installation instructions of ddpdemo](https://github.com/DUNE-DAQ/ddpdemo/wiki/Installing-and-Running)
Now again I'm doing the environment setup. 
Because I have to rebuild my environment but the script was called before, I log off and in again.
It seems it is successful. 
I'm trying to build again and I finally have the first error that is related to ddpdemo/CMakeLists.txt 
```
CMake Error at ddpdemo/CMakeLists.txt:15 (daq_point_build_to):
  Unknown CMake command "daq_point_build_to".
```
I changed the library definition in our `CMakeLists.txt` according to the new definitions and I got proper compile errors on our code. 
