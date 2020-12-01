01-Dec-2020, KAB: This page is intended to describe the characteristics of the ReadoutApp that we will provide to test environments like the ColdBox at CERN NP04, and ICEBERG at Fermilab.

Let's start by describing what we want to see at the end of the chain, the data that is written to disk...

Let's say that files will be written to a configurable directory with some amount of configure-ability to the filenames.  We expect that there will be well-defined "runs" at these teststands, but no subruns.  We'll say that the data from each TriggerRecord ("event") should be written to the same file.  Files should have a configurable maximum size, and when that size is reached, the data-writing module will switch to a new file.  Subsequent files for the same run will be identified by an incrementing integer that we will refer to as the "file index".  We will initially only support one data-writing module per run, so that we don't have to separately identify files from different data loggers.  In the unlikely(?) event that one TriggerRecord is larger than the configured max file size, we will still write that single TR to a single file (we will not commit to splitting individual TRs across files at this point in time).

Let's say that filenames will have the form of `<configurable-prefix>_run<zero-padded-run-number>_<configurable-file-index-prefix><zero-padded-file-index-number>.hdf5`.
* example: coldbox_run00023_index0013.hdf5

compre to PDSP filenames in a collapsible section
<details><summary>Some additional information</summary>

asdasfd

</details>

How will the data-writing DAQModule get the run number?  Via the Start command, presumably.
