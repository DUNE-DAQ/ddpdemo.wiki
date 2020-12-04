03-Dec-2020, KAB: This page is intended to describe some of the desired characteristics of the _downstream_ part of the first version of the ReadoutApp, and to provide information that will help us make choices about the design of those downstream parts.  (We expect that the ReadoutApp will be used at test environments like the ColdBox at CERN and ICEBERG at Fermilab.)

I'm hopeful that it covers most of the topics that we need to plan in the short term, but I'm sure that there will be changes as we go.

# Expectations

We expect that the initial ReadoutApp will run as a single DAQProcess, it will internally trigger and produce data that is grouped into TriggerRecords, and it will write the data into HDF5 files on disk.  The data from a single TriggerRecord will be contained within a single raw data file, but over the course of a run, the stream of TriggerRecords may be written to multiple files in order to keep the size of each individual file within a reasonable limit.

Inside the ReadoutApp, one or more Readout DAQModules will take care of reading out the electronics, internally triggering, and packaging the data into appropriate structures.  The last-stage Readout module will pass units of data which we will call Fragments to a data-writing DAQModule within the same process, and the data-writing module will store the Fragments on disk.  This is illustrated in this simple diagram:

![SimpleReadoutAppDiagram](https://user-images.githubusercontent.com/36311946/101045948-47971a80-3546-11eb-86b9-af90b9056d9b.png)

The contents of an individual Fragment can, and likely will, vary depending on the type of detector and/or electronics that is being read out and the configuration of the firmware and software that does that readout.  However, independent of what is inside a Fragment, the data-writing module will treat each one as an atomic unit that should be kept intact, and it will package the data in a way that seeks to provide easy access to each of those Fragments downstream.  In practical terms, someone looking at the data that has been written by the ReadoutApp will be able to access the data at the granularity of Fragments.  The ReadoutApp will not enforce any higher-level grouping (which might make granular access harder), nor will it split up Fragments into smaller pieces.

# Output files

Let's start by describing what we want to see at the output of the ReadoutApp, the data that is written to disk...

## Raw data file names and locations

Let's say that files will be written to a configurable directory with some amount of configure-ability to the filenames.  We expect that there will be well-defined data-taking runs at these teststands, each with a unique Run Number, and we don't expect that there will be subruns assigned to the data.  We'll say that the data from each TriggerRecord ("event") should be written to a single file.  Files should have a configurable maximum size, and when that size is reached, the data-writing module will switch to a new file.  Subsequent files for the same run will be identified by an incrementing integer that we will refer to as the "File Index".  We will initially only support one data-writing module per ReadoutApp, so we won't have to separately identify files from different Data Loggers.  In the unlikely(?) event that one TriggerRecord is larger than the configured max file size, we will still write that single TR to a single file. (That is, we will not commit to splitting individual TRs across files at this point in time.)  We plan to write the data in HDF5 format, so we will use a filename extension of ".hdf5".

Let's say that filenames will have the form of `<configurable-prefix>_run<zero-padded-run-number>_<configurable-file-index-prefix><zero-padded-file-index-number>.hdf5`.
* example: coldbox_run00023_index0013.hdf5

<details><summary>Reminder about PDSP raw data filenames</summary>

***
Raw data filenames at protoDUNE Single Phase had the following form:

* `np04_raw_run007516_0023_dl4.root`

where 
* the "np04_raw" prefix was agreed-upon by offline and online folks
* the "run" prefix to the Run Number was agreed-upon with the offline, and the zero-padding of the Run Number to 6 digits was also agreed-upon
* the "0023" was the 4-digit File Index number.  (File indices were needed since a given Data Logger would close one file and open another in a single run when the original file reached a specified maximum file size.)
* the "dl4" substring indicated which Data Logger wrote the file.  The "dl" prefix was a constant string, and the associated number varied from 1 to 16.
*** 
</details>

<details><summary>Questions about this part</summary>

1. How will the data-writing DAQModule get the Run Number that it will use in the filename?  Presumably from the `Start` command that is receives.
1. Should we provide a mechanism to prevent the over-writing of files if the same Run Number is used for two different runs?

</details>

<details><summary>Configuration parameters that I've mentioned so far</summary>

* directory where raw data files will be written
* filename overall prefix
* number of Run Number digits in the filename
* prefix for the File Index substring in the filename
* number of File Index digits in the filename
* maximum file size

</details>

<details><summary>Ramifications on dunedaq::Fragment</summary>
None?
</details>

<details><summary>Ramifications on the data-writing module</summary>

We will need to add the confiugure-ability of filenames, if what is proposed here is accepted.

I suspect that we will need to add the Run Number to the StorageKey.

In our `write()` methods, we will need to take into account the maximum file size so that we close one file and open another, when that is needed.  We will need to keep track of the File Index as part of this.

In our `read()` methods, we will need to do some amount of searching for a requested TriggerRecord, if there is more than one raw data file for the requested Run Number.

</details>

## Raw data file contents

We plan to write the data in HDF5 format, and we will describe here the details of the HDF5 Groups, DataSets, and Attributes that will be written to each file.

### File Attributes

I propose to have the following File Attributes in each HDF5 file.  Some of these are motivated by the need to produce a "BareBonesFileCatalogueMetadataFile" that is used by the File Transfer System to initially catalogue each raw data file as part of transferring it to offline storage.
* _dunedaq HDF attributes_ version number (this allows us to track changes made to Attributes at any level in these files)
* _group and dataset_ version number (this allows us to evolve and/or support different layouts of Groups and DataSets in these files; see the next section for the initial proposed layout)
* Run Number (for BareBonesFileCatalogueMetadataFile)
* number of TriggerRecords in the file (for BareBonesFileCatalogueMetadataFile)
* list of the TriggerRecord numbers contained in this file (for BareBonesFileCatalogueMetadataFile)
* the first TriggerRecord number in the file (for BareBonesFileCatalogueMetadataFile)
* the last TriggerRecord number in the file (for BareBonesFileCatalogueMetadataFile)
* the list of detector components included in the run (for BareBonesFileCatalogueMetadataFile; we'll need to work out how to provide this information to the data-writing module and how to represent it in this Attribute)

<details><summary>Comments on these and other possible File Attributes</summary>

Some of the Attributes listed above are not strictly needed to interpret the data in the file.  For example:

* In principle, the Run Number could be determined from the name of the file, but it might be risky to count on the filename for that.  
   * If/when there could be TriggerRecords from more than one run in a single file, we will need a way to represent that.
* The number of TriggerRecords could be determined with an HDF5 library function call.  We will need to understand whether it is easier or faster to have an Attribute that contains the number of TRs.

There were several other fields that we typically stored in the BareBonesFileCatalogueMetadataFiles that we provided to the File Transfer System at protoDUNE Single Phase.  These included the name of the DAQ configuration that was used in the run, the run type (e.g. "test"), and a "data tier" (e.g. "raw").  Some of these might be able to be populated with constant strings when each BareBonesFileCatalogueMetadataFile is created, but some of them may need to come from the DAQ.  For the latter, we will need to think about how such information might be provided.
</details>

<details><summary>Configuration parameters that may be needed</summary>
None additional?
</details>

<details><summary>Ramifications on dunedaq::Fragment</summary>
None?
</details>

<details><summary>Ramifications on the data-writing module</summary>
We will need to add code to determine the values for these attributes and then add them to all of the files that we create.
</details>

### Groups and DataSets

For the layout of the data within the file, I propose the following model:
* top-level Groups for each TriggerRecord, with the Group name including the TriggerRecord Number
* within each TR Group, Groups that identify the detector type, e.g. "FELIX" or "TPC"
* within each detector type Group, DataSets that contain the individual data fragments.  These DataSets will have names that somehow include the subset of the detector that the data was acquired from (e.g. Link Number). 
* the contents of the DataSets will be the full contents of whatever Fragments are produced by the DAQ system.  If we choose to package the raw data that is read out of the electronics as a dunedaq::Fragment that has useful information in its header, then we will store the full dunedaq::Fragment contents in the HDF5 DataSets.
* I propose that the HDF5 data type that will be used for storing data in DataSets will be byte-based (e.g. `char` or `int8_t`).  We can certainly consider alternatives, but I don't know that anyone has done investigations that show that one data type is better than another.  

Two examples of this layout of Groups and DataSets, using different patterns for the names, are the following:
```
/TriggerRecord00001                     /00001
  /FELIX                                  /TPC
    /Link00                                 /00
    /Link01                                 /01
/TriggerRecord00002                     /00002
  /FELIX                                  /TPC
    /Link00                                 /00
    /Link01                                 /01
...
```

<details><summary>Questions and comments on the Group and DataSet names</summary>

***

1. We need to work out whether the names of the top-level Groups include a prefix string (e.g. "TriggerRecord") and whether the TriggerRecord Number is zero-padded.  It would be simplest to start with neither of those.  If we do that, we should keep in mind that a request for them may come at a later time.  Possible options include:
   * "1" (bare TriggerRecord Number)
   * &#x1F499; "00001" (zero-padded TriggerRecord Number) &#x1F499;
   * "TriggerRecord1" (TriggerRecord Number with prefix)
   * "TriggerRecord0001" (zero-padded TriggerRecord Number with prefix)
1. There is a similar question for the DataSet names (e.g. "Link00"), but there is also a larger question of how to best identify the data fragments.  Should these simply be identified by Link Number, or should it use a more forward-looking approach such as including an APA number or some other geographic identifier.  Some possibilities:
   * "1" (a bare indentifier, which could possibly be interpreted differently for different Detector Types)
   * &#x1F499; "0001" (zero-padded bare identifier) &#x1F499;
   * "Link0001" (a descriptive prefix plus an numeric identifier [zero-padded or not])
   * "APA1/Link01"
   * "APA1.1"
   * "Fragment01"
1. In the medium-term, we will want the Detector Type string (e.g. "FELIX") to be driven by the data.  If however, we expect to initially be only reading out one type of detector at a time, we could make that string &#x1F499; a configuration parameter in the data-writing DAQModule. &#x1F499;
   * in order to support the data-driven Detector Type string in the medium-term, we will likely need a translation between a numeric identifier in the data and the string which should be used in the HDF5 file.

***

</details>

<details><summary>Configuration parameters that may be needed</summary>
* the data-writing module will need to be told the layout structure to use when storing the data in the HDF5 file
* depending on the naming convention that is chosen, parameters may be needed to specify Group or DataSet names and the number of digits to be included in the names
</details>

<details><summary>Ramifications on dunedaq::Fragment</summary>
The TriggerRecord Number, the Detector Type, and whatever geographic location information is used for the DataSet names must be available.
</details>

<details><summary>Ramifications on the data-writing module</summary>
...coming soon...
</details>

Here are some possibilities for Group and DataSet Attributes:

1. for the top-level, TriggerRecord Groups:
   * Run Number (this may be redundant, but it might also be forward-looking to a time when TRs from multiple runs can be stored in a single file)
   * TriggerRecord Number (this will be in the Group name, but it might be convenient to have it as an Attribute also)
   * TriggerRecord timestamp (this is the single timestamp that best identifies the TR; this value will presumably be in the raw data Fragment headers, but it might be useful to have it accessible from the top-level group)
   * TriggerRecord time window start
   * TriggerRecord time window end
      * do we want or need these two times (start and end)?  If so, what would they mean?  The envelope of times that are represented by the data in the Fragments?  Or, do they correspond to the window that was sent to the Dataflow and Upstream DAQ subsystems to specify the data that is read out and stored in the TriggerRecord.  If this latter option is what we want, how do we obtain this information? (Maybe from the "requested" time window values from the Fragments. However, when/if we add in region-of-interest readout, it's not clear what a whole-TR time window would be.)
   * the list of expected fragments (how do we efficiently include this?)
   * the list of actual fragments present (how do we efficiently include this?)
   * record type (we should talk about what this means)
   * error bits?
   * [would it be helpful to have?] a datetime string that provides a human-readable copy of the TriggerRecord timestamp
1. for the Detector Type Groups
   * none?
1. for the Fragment DataSets:
   * NB: we expect that all of these will be available within the DataSet contents (dunedaq::Fragment header).  However, it may be useful to have them accessible as Attributes.
   * data size in bytes
   * TriggerRecord Number
   * TriggerRecord timestamp
   * requested time window start
   * requested time window end
   * actual time window start
   * actual time window end
   * Link Number or other geographic identifier
   * checksum?

<details><summary>Configuration parameters that may be needed</summary>
None?
</details>

<details><summary>Ramifications on dunedaq::Fragment</summary>
All of these fields need to be available.
</details>

<details><summary>Ramifications on the data-writing module</summary>
The Attributes need to be created.  Beyond that?
</details>

### Incorporating Time Slices into these proposals

I suspect that we will not need to support time-slice-based readout of the data in the initial version of the ReadoutApp.  However, it would be ideal if the data structures and HDF5 structure that we create for handling TriggerRecords could also handle TimeSlices.  To get a start on that, I would propose that any TriggerRecord Number field that we have mentioned here be populated with the timestamp of the start of the TimeSlice window, when the data fragment contains a time slice instead of a trigger record.

<details><summary>Ramifications on dunedaq::Fragment</summary>
Ideally, we will be able to define header fields that support both types of readout.  However, the "record type" field that is listed as a candidate for the dunedaq::Fragment header might be one way to indicate TriggerRecord vs. TimeSlice.
</details>

<details><summary>Ramifications on the data-writing module</summary>
TBD
</details>

# Inter-module communication

As mentioned above, data Fragments will be passed from a Readout DAQModule to the data-writing DAQModule in a structure that we are currently calling `dunedaq::Fragment` (a different name is certainly possible).  Our proposal is that the dunedaq::Fragment be represented as a C++ class that is contained in a repository (and library) that is dedicated to data structures that are managed by the DAQ.  This repo/library should contain whatever helper classes are needed for the dunedaq::Fragment, but it should not include Overlay classes (aka unpacker routines) that are used to interpret the data that is produced by detector electronics.

## dunedaq::Fragment header fields

Ideas so far:
* size
* _dunedaq::Fragment header_ version
* TriggerRecord Number
* TriggerRecord timestamp
* requested time window start [timestamp]
* requested time window end [timestamp]
* actual time window start [timestamp]
* actual time window end [timestamp]
* field(s) that indicate which type of detector, and which part of that detector, this fragment came from (this could be 'fragment type' and 'link ID')
* checksum?
* flags for completeness and validity?  other error bits?
* an integer field that helps with the tracking of fragments within the DAQ (fragment ID)?

I expect that efficient ways of represent detector types, and locations within them, should be one of our initial investigations.

## dunedaq::Fragment optional, detector-specific header fields

In the Fragment class that was provided in _artdaq_ (artdaq::Fragment), there was support for including fragment-type-specific additional header information.  This optional block was called the "fragment metadata", and it was stored in memory between the artdaq::Fragment header and the raw data that was read out of the electronics, as shown here:

*` <artdaq::Fragment header><optional artdaq::Fragment "metadata"><the data blob that was read out of the electronics>`

The purpose of this fragment "metadata" was to allow detector-electronics-specific readout software to add header fields to the raw data blob that would help identify it and decode it in later processing.  This "fragment metadata" was **not** seen by the _artdaq_ data-movement code.

When the initial versions of _artdaq_ were being developed, some of its users felt that it would be convenient to have support for this software-provided detector-specific header information included in artdaq::Fragment.  But, of course, that is not strictly necessary.  The readout software for each type of detector could prepend additional header information to the raw electronics data without artdaq::Fragment or dunedaq::Fragment knowing about it.

We should talk about whether we want to support this type of functionality in dunedaq::Fragment, and if we decide that we do want it, I would strongly recommend a different name than "metadata".  This term is quite overloaded, and I'm sure that we can come up with a better name.  "Software-provided fragment-type-specific header information" or "Software-provided detector-specific header information" are much too wordy, but one of them might be a reasonable description of this header information.

If we decide to support this layer of header information, we should agree that it becomes part of the raw data, and we should be clear that we do not expect dataflow applications to make use of it in any way.

## dunedaq::Fragment class interface

It is obvious that within the ReadoutApp, the two sets of developers who will make use of a dunedaq::Fragment class will be readout module developer(s) and data-writing module developer(s).  

From the perspective of the data-writing module, I expect that there is just a small amount of substantive feedback on the interface of the dunedaq::Fragment class.  The data-writing code will need to know the starting location of the fragment in memory, and it will need to know the size of the fragment.  I believe that this translates into a request for two methods:
* get fragment start address [const]
* get fragment size (in bytes, presumably) [const]

To get input from a readout module developer, I talked with Roland.  Based on that, I propose the following:

* Constructors:
   * dunedaq::Fragment(void* buffer, size_t size); // copies content into underlying buffer from void* memory location, size bytes.
   * dunedaq::Fragment(size_t size=0); // creates underlying user payload buffer with size_t 0 bytes, or if specified, with "number_of_bytes_to_reserver_for_payload".
   * dunedaq::Fragment(dunedaq::Fragment&& frag) // move constructor for forwarding
* Methods:
   * get size
   * get payload start address [not const]
   * setHeader(FragmentHeaderType header)
   * addMetadata(FragSpecificMetadataStruct meta)  [need better name!]
   * resize?

## Possible re-use of pieces of artdaq::Fragment

As we've discussed previously, there are elements of the existing artdaq::Fragment class (and its helper classes) that match well with what we need for dunedaq::Fragment.  As such, we should investigate what pieces we can/should reuse.
I propose that this be one of our first topics of investigation.