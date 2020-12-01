01-Dec-2020, KAB: This page is intended to describe the characteristics of the ReadoutApp that we will provide to test environments like the ColdBox at CERN NP04, and at ICEBERG.

Let's start by describing what we want to see at the end of the chain, the data that is written to disk...

Let's say that files will be written to a configurable directory with some amount of configure-ability to the filenames.  We expect that there will be well-defined "runs" at these teststands, but no subruns.  We'll say that the data from each TriggerRecord ("event") should be written to the same file.  Files should have a configurable maximum size, and when that size is reached, the data-writing module should switch to a new file.  In the unlikely(?) event that one TriggerRecord is larger than the configured max file size, we will still write that single TR to a single file (we will not commit to splitting individual TRs across files at this point in time).
For now, we will say that 
* we'll support filenames 