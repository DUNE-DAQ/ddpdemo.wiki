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

