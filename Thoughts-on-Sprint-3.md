20-Nov-2020, new notes, KAB

Possible stages:
1. Update to DAQ SW Suite v2.0 (what we're doing now)
   * update to daq-buildtools v1.3.0 [this may be complete, but we should confirm]
   * update to code generation (daq-cmake v?, moo v0.4.1?) [I suspect that we will need to modify what we have done so far to take advantage of code-generation features in daq-cmake.  In any case, we need to create 'schema' files for the data-combiner-dem, data-writer-demo, and data-reader-demo.)
   * switch to a model in which DataStore instances are dynamically created.  [This is the work that Marco has been doing (on the _DataStoreFactory_ branch, I believe).  I expect that these changes will impact the 'schema' files that we create.]
1. Prepare for data-writing within a simple ReadoutApp
   * This could be the focus of 'Sprint 4'...
   * A dependency: in collaboration with Roland, we should understand what type of data will be delivered to the "data-writing" part of a simple ReadoutApp and how sophisticated we want to make the interface between the "readout" and "data-writing" parts of this simple App.
      * One possibility is that the "readout" code simply calls data-storage library routines, providing the data to be written as simple blocks of bytes.  This may be the simplest option for the "data-writing" code; we would repackage the library and do some cleanup, but the basics are already there.
      * Another possibility is that the "readout" code transfers data to a "data-writing" module via a Queue in the ReadoutApp.  This option splits into two alternatives:
         * The data is passed between the modules as an array of bytes.
         * The data is passed between the modules inside a container class, such as the dunedaq::Fragment that we have started discussing.
      * If the data is passed between modules as an array of bytes, we could either
         * provide very little (almost none) ability to identify the data with the HDF5 filenames and the names of the Groups and DataSets within the files
         * come up with a temporary way to identify the data
      * If the data is passed between modules inside a container class (e.g. dunedaq::Fragment), then the basics of that container class will need to be worked out and the people to do that work will need to be identified.  (If we take it on, it might become the focus of a Sprint 3.5...)
      * And, if the data is passed between DAQModules via a Queue, then part of the "data-storage" work will be the creation of the "data-writing" module.
   * In any case, we should be clear about the deliverables of this stage.  I would propose the following:
      * a dedicated (new) repository for all of the data-store-related non-plugin code that we have developed so far.  That is, DataStore, StorageKey, KeyedDataBlock, HDF5KeyTranslator, HDF5FileUtils, HDF5DataStore, and TrashCanDataStore.
      * if we create a "data-writing" module, we put it in that new repo
      * we keep 'demo' apps in the _ddpdemo_ repo
      * we should clearly document what the data will look like when it is written to disk from the ReadoutApp (expected filenames, expected groupings within the HDF5 file)
   * As part of moving the core classes to a new repository, I propose that we make several 'cleanup' changes:
      * change the "event" name in StorageKey
      * continue the process of grouping StorageKey infrastructure in one or two files (e.g. common routines for files and paths).  Start using zero-padded numbers in HDF5 files so that they are display in the expected sort order in various HDF5 tools.
      * think about providing a StorageKey version in the HDF5 file Attributes
      * move method definitions to *.cpp files
      * add some ERS messages to the DataGenerator and DataCombiner demos to show the user that things are happening in the Running state
      * [this is actually a cleanup of our demo app code] start making use of generated Conf structs to access configuration parameters
1. Work on a demo of the DFO (dataflow orchestrator)
   * working on 'dataflow apps' is part of the overall DFWG plan, so this would be in line with that
   * it would allow us to start working with the inter-process messaging library
   * the deliverable could be a set of three demo Apps, one which periodically generates fake Trigger Decision messages, one which demonstrates the DFO functions, and one which pretends to be data collection task.  (These three tasks can be seen on the DF-UD interface diagram.)

Other ideas:
* data samples for offline?
   * ICEBERG plans/opportunities to test new software and data format?

***


30-Oct-2020, KAB

### Several categories of possible work

Packaging
* code library; new repo?
  * do we have a volunteer to talk with SW Coordination folks and look at existing patterns to make a recommendation in this area?
  * [there are some additional details on what is needed for this in the _Possible Deliverables_ section below]
  * documentation on what the existing code provides (and how to use it)?
* DAQModule to read from Queue and write to DataStore?  
  * need to understand what is needed. Do we need serialization, or will we just get array of bytes?
  * do we have a volunteer to talk with Roland to learn what the interface should be?  That is, what will be the C++ type of the objects that we read from the Queue?
  * [there are some additional details on what is needed for this in the _Possible Deliverables_ section below]

Conversion to DAQ SW Suite 1.2.1
* update to new daq-buildtools
* update to new command+data model
* I’m not sure whether (or when) we want to commit to this, since there is still development on v1.2.1
* Marco and I are working on understanding what will be needed for these
* Marco mentioned that he is talking with Brett about the extent to which we use code generation.  Currently, it is used to generate header files and sample JSON command+data files, but it leaves the changes to user code to users.  Marco wonders whether code generation could be used to generate 'everything that needs to change when a schema changes'.  [Our sense was that if user code might automatically be changed when a schema changed, then there would need to be some sort of well-defined boundary between auto-generated user code and manually edited user code.]
  * This discussion will certainly continue, but Marco and Adam suggested that we separate our thinking about Sprint 3 from that.  For our upcoming work, we would just make use of the current model that has header files being generated.
    * &#x1F536; Even with this good choice, we still need to understand whether we have enough information to make the minimal changes to _ddpdemo_ to work with the new command+data model. &#x1F536;
  * I wondered whether people can edit the generated JSON to change a parameter value at runtime.  Marco felt that we could.

Deferred tasks, cleanup, minor improvements

### Possible deliverables

1. Data storage software library with DataStore interface, HDF5 DataStore implementation, and possibly(??) a re-usable DAQModule for writing data
1. Demo app that creates fake data in the format that is expected from the Readout App UpstreamDAQ DAQModule(s), puts the data on a Queue, and then reads the data off the Queue and writes it to an HDF5 file.
   * DAQProcess:  FakeReadoutModule [DAQModule1] --> Queue(TypeX) --> DataWriterModule [DAQModule2]
   * &#x1F536; Adam will talk with Roland to ask about several things: &#x1F536;
      * What is the DAQModule/Queue structure of the Readout App so far?  (Maybe Roland already has a FakeDataProducer and a BinaryDataWriter that talk via a Queue.)
      * What level of conversion to v1.2.1 DAQ Suite tools is Roland comfortable committing to?
      * What is the expected handling of TriggerPrimitives vs. raw data in the Readout App?  Since we expect TriggerPrimitives to be relatively small, we expect that they should be aggregated before being written to disk.  What should we plan for in this area?
      * Adding a question or two on 03-Nov:
         * What will the stored data look like inside each HDF5 DataSet?  (We don't need to know this for our _ddpdemo_ work, but it will be useful to know in our discussions with offline colleagues.)
1. [unlikely at this time: ROOT file DataStore]
1. [unlikely at this time: HDF5 file data-packaging features like file size limit]

### Laundry list of Deferred tasks, cleanup, minor improvements

Dynamic instantiation of DataStore instances

Support for different DataSet data types within HDF5 files

Little things:
* move method definitions to *.cpp files
* zero-pad top-level group names in HDF5 files
* group StorageKey-related utility functions in one class/file

Unit test ideas
* a test that checks for memory leaks
* a test that confirms that reading & writing isn’t affected by whether one uses the same DataStore object or not
