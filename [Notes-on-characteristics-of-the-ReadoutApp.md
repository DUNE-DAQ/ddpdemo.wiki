01-Dec-2020, KAB: This page is intended to describe the characteristics of the ReadoutApp that we will provide to test environments like the ColdBox at CERN NP04, and ICEBERG at Fermilab.

Let's start by describing what we want to see at the end of the chain, the data that is written to disk...

Let's say that files will be written to a configurable directory with some amount of configure-ability to the filenames.  We expect that there will be well-defined "runs" at these teststands, but no subruns.  We'll say that the data from each TriggerRecord ("event") should be written to the same file.  Files should have a configurable maximum size, and when that size is reached, the data-writing module will switch to a new file.  Subsequent files for the same run will be identified by an incrementing integer that we will refer to as the "file index".  We will initially only support one data-writing module per run, so that we don't have to separately identify files from different data loggers.  In the unlikely(?) event that one TriggerRecord is larger than the configured max file size, we will still write that single TR to a single file (we will not commit to splitting individual TRs across files at this point in time).

Let's say that filenames will have the form of `<configurable-prefix>_run<zero-padded-run-number>_<configurable-file-index-prefix><zero-padded-file-index-number>.hdf5`.
* example: coldbox_run00023_index0013.hdf5

<details><summary>Reminder about PDSP raw data filenames</summary>
Raw data filenames at protoDUNE Single Phase had the following form:

* np04_raw_run011226_0001_dl1.root

where 
* the "np04_raw" prefix was agreed-upon by offline and online folks
* the "run" prefix to the run number was agreed-upon with the offline, and the zero-padding of the run number to 6 digits was also agreed-upon
* the "0001" was the 4-digit file index number
* the "dl1" indicated which Data Logger wrote the file.  The "dl" prefix was fixed, and the associated number varied from 1 to 16.
</details>

<details><summary>Configuration parameters that I've mentioned so far</summary>

* maximum file size

</details>

<details><summary>Questions about this part</summary>

1. How will the data-writing DAQModule get the run number that it will use in the filename?  Presumably from the `Start` command that is receives.

</details>

How will the data-writing DAQModule get the run number?  Via the Start command, presumably.
