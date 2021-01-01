Notes for 17-Dec-2020 (items for discussion, AAA)

> Discussed with Alessandro, we have a repository now

> Skeleton of module, preparing all the logic

> configuration max file size is READY

> Storage Key is READY. Thanks a lot to the wiki page

> Shall we keep the operational modes? I think yes, we can delete it later

> Giovanna a few months ago said we should not use "event". Is it still the 

> What if geoID does not exist or link number does not exist? 
> |
> |
> .----> add a dummy value? Don't worry for now

> Discuss adding a flag option for writing
> write(datablock) ---> write(datablock, count) --> remove count and reimplement

> What about the following:     outputDataStore_->write(TriggerRecordHeaderObject); ?? 
> |
> |
> .----> add a special write method only for TriggerRecordHeaderObject ? 

> HDF5 mapping proposal: group within group 

> /TriggerRecord0000001   --->  HDF5 GROUP
>   /TriggerRecordHeader  --->  HDF5 DATASET
>   /TPC (GeoID)          --->  HDF5 GROUP
>     /APA###             --->  HDF5 GROUP
>       /Link##           --->  HDF5 DATASET
>   /PDS                  --->  HDF5 GROUP
>     /APA###             --->  HDF5 GROUP
>       /Link##           --->  HDF5 DATASET

> OR the following one

> TriggerNumber                  --->  HDF5 GROUP
> 	TriggerRecordHeader    --->  HDF5 DATASET
> 	DetectorType.......... --->  HDF5 GROUP
> 		APANumber  --->  HDF5 GROUP
> 			LinkNumber --->  HDF5 DATASET

> How to add the trigger record Header? 

> What is "prefix for the File Index substring in the filename"? And how different is it from the filename overall prefix?

> 🔸number of Run Number digits in the filename🔸
> 🔸number of File Index digits in the filename🔸

> I AGREE WITH ALL OF THESE:
> -- As I've mentioned before, I would like to see routines that translate between filenames and StorageKeys, and between HDF5 internals and StorageKeys, be organized in a way that is easy to maintain. (Those routines could accept arguments of the StorageKey in question and whichever of the configuration parameter sets listed above are appropriate.)

> -- To get the start address and size from a Fragment (to put in our KeyedDataBlocks), we would use the get_storage_location() and get_size() methods

> -- I see that TriggerRecord has a method that returns a vector of pointers to Fragments. So, we can iterate over those for our calls to DataStore::write().

> Next steps:

> -- Implement the HDF5 layout
> -- Use the "right methods names" that Eric has implemented
> -- Check all the HDF5 utilities and translation tools (I checked 40% of them)
> -- 1 day to implement and 1 day to debug. I can do it 

> Ask Kurt for skeleton of a module

> Future: fix also the unit tests for storage keys, etc.

Notes from 17-Dec-2020 DDPDEMO meeting (KAB):

1) update the skeleton in ddpdemo to use dataformats and dfmessages (switch from FakeTrigDec to TriggerDecision)
2) populate the dfmodules repo with most of the stuff from ddpdemo
3) verify that the minidaq-app.jsonnet in the new minidaqapp repo works

RequestGenerator sends TriggerDecision to FragmentReceiver before sending DataRequests to Readout Scope? yes!

Notes for 17-Dec-2020 discussion (KAB):
* For reference, I'm looking at [the data structures in Eric's repo](https://github.com/eflumerf/dataformats/tree/eflumerf/MergeCDFIntoDataFormats/include/dataformats), as of 16-Dec 15:15 CST...
* For the DataWriter module in the MiniDAQApp, I believe that we want the following &#x1F539;StorageKey fields&#x1F539; :
   1. &#x1F539;run number&#x1F539; (which is given to the DataWriter module at the "start" transition; actually, I see that it is also in Fragment and TriggerRecord)
   1. &#x1F539;trigger number&#x1F539; (available from the TriggerRecord and Fragment objects)
   1. &#x1F539;detector type&#x1F539; (the Fragment class has a get_fragment_type() method which returns a number.  For the HDF5 file, we want to store a detector type string, so we will need a translation between the fragment type number and the detector type string.  We can hard-code this for now, and talk with Roland soon about what numbers he will populate these fragment_types with.  In any case, my sense is that we want StorageKey to contain a string detector_type.)
   1. &#x1F539;APA number&#x1F539; (available from fragment.get_link_ID().APA_number)
   1. &#x1F539;link number&#x1F539; (available from fragment.get_link_ID().link_number)
* Also, I believe that we will want at least the following &#x1F538;configuration parameters for the DataWriter module&#x1F538;:
   * (of course, we will provide reasonable default values for all of these so users won't have to specify them unless they want to do so)
   * file-related parameters ([reference](https://github.com/DUNE-DAQ/ddpdemo/wiki/Notes-on-characteristics-and-plans-for-the-ReadoutApp#raw-data-file-names-and-locations))
      1. &#x1F538;operational mode&#x1F538; (we already have this in _ddpdemo_)
      1. &#x1F538;directory where raw data files will be written&#x1F538; (we already have this in _ddpdemo_)
      1. &#x1F538;filename overall prefix&#x1F538; (we already have this in _ddpdemo_, I believe)
      1. &#x1F538;number of Run Number digits in the filename&#x1F538;
      1. &#x1F538;prefix for the File Index substring in the filename&#x1F538;
      1. &#x1F538;number of File Index digits in the filename&#x1F538;
      1. &#x1F538;maximum file size&#x1F538;
   * parameters related to HDF5 internals ([reference](https://github.com/DUNE-DAQ/ddpdemo/wiki/Notes-on-characteristics-and-plans-for-the-ReadoutApp#groups-and-datasets))
      1. &#x1F538;HDF5 Group/DataSet layout model&#x1F538; (for example, will the Links be the DataSets or will Detector Types be the DataSets? At the start, we will only have one model, but folks may ask for alternatives)
      1. &#x1F538;number of digits in the TriggerRecord number&#x1F538;
      1. &#x1F538;number of digits in the APA number&#x1F538;
      1. &#x1F538;number of digits in the Link number&#x1F538;
      1. do we want to allow configuration of the "APA" and "Link" prefix strings?
   * a comment on implementation details:  thanks to our code-generation facility, we will have structures that encapsulate these parameters.  This will make the utility methods that we create (described below) a little easier to deal with.
* As I've mentioned before, I would like to see routines that translate between filenames and StorageKeys, and between HDF5 internals and StorageKeys, be organized in a way that is easy to maintain.  (Those routines could accept arguments of the StorageKey in question and whichever of the configuration parameter sets listed above are appropriate.)
* To get the start address and size from a Fragment (to put in our KeyedDataBlocks), we would use the get_storage_location() and get_size() methods
* I see that TriggerRecord has a method that returns a vector of pointers to Fragments.  So, we can iterate over those for our calls to DataStore::write().

14-Dec-2020, Monday, discussion of ReadoutApp DF Scope, Kurt's notes
* We talked about the need to have methods in the `Fragment` class to allow us to fetch its overall start address and overall size:
```
Fragment
 Void* getStartAddress
 size_t getOverallSize
 void* getPayloadAddress
 size_t getPayloadSize
```
* With this, we can construct KeyedDataBlocks with calls like `KeyedDataBlock(frag.getStartAddress(), frag.getOverallSize(), …)`
* We discussed that we will not create a KeyedDataBlock constructor that takes a Fragment as an argument, at this itme.
* Adam comment: for configuration, we will need to add max file size
* Adam needs to follow up with Alessandro about what goes into the "dataflow" GitHub repo.  Here are some of our expectations:
   * DAQModules (i.e. FragmentReceiver, RequestGenerator, and DataWriter)
   * KeyedDataBlock, StorageKey, other C++ classes that are used by the above DAQModules\
      * we expect that these will be packaged in a library
   * tests (interactive/system) and unit tests
   * we also talked about mentioning what packages we expect this one to depend on:  DataFlowMessages, CommonDataFormats, HighFive, etc
* We talked about the usefulness of a skeleton 'application' that would show how to start working on modules within an app that has numerous Queues.

10-Dec-2020, Thursday (?), discussion of ReadoutApp DF Scope, Kurt's notes
* Ask Roland about the order in which Fragments will be delivered to the FragmentReceiver.  Also, out of curiosity, ask him why he would like the Fragment constructor to accept a ist of pointers.
* Adam: new repo; DataWritingModule changes
* Kurt: take one last look at DataStoreFactory branch; will think about config of ReadoutApp/DF parts
* Marco: FragmentReceiver
* Carlos: RequestGenerator

01-Dec-2020, Meeting to catch up on recent work, developments; Kurt's notes
* Adam, Marco, Kurt
* here are notes from the meeting
```
Topics:
* ddpdemo v0.3.0 (updates for dunedaq-v2.0.0 and dynamic DataStore creation)
  * not much work in last week (Kurt and Marco)
  * Marco: documentation (creating your own DAQModule), test against tagged dunedaq-v2.0.0
  * it would be nice to sometime meet daily and finish up v0.3; when to start?
* ReadoutApp
  * I’m working on a proposal for the HDF5 file contents  (it will be good to present a concrete proposal to stakeholders when we’re ready [possibly iterate internally])
* dunedaq::Fragment
  * team of N people, some are consultants, some are part of the team, :  Us, Eric, Roland (consultant at least), GLM?, Phil?
    * of course, everyone will have a chance to comment at some point in time
  * data blob
  * header fields
  * artdaq ‘metadata’
  * artdaq (partial) reuse - additional classes
  * usage cases / interface (i’ve talked a bit with Roland)
  * start with dunedaq::Fragment class look and feel

*** DRAFT/WorkInProgress: proposal for ReadoutApp raw data HDF5 file contents ***

File Attributes:
* storage key pattern version number
* number of trigger records in the file
* list of the trigger record numbers contained in this file

[Group] TriggerRecord00001 (group name prefix and zero-padding configurable)
* [Attribute] TriggerRecord number
* [Attribute] TriggerRecord timestamp (number)
* [Attribute] TriggerRecord timestamp (datetime string)?
* [Attribute] TriggerRecord time window start
* [Attribute] TriggerRecord time window end
* [Attribute] expected fragments (listed by identifier?)
* [Attribute] actual fragments present (listed by identifier?)
* [Group] FELIX (group name initially configurable, later will be determined from data)
  * [DataSet] Link01 (dataset name prefix and zero-padding configurable)
    * [Attribute] TriggerRecord number
    * [Attribute] TriggerRecord  timestamp (number)
    * [Attribute] Fragment time window start
    * [Attribute] Fragment time window end
    * [Attribute] Link number
```

03-Nov-2020, Discussion of Sprint 3 possibilities, Kurt's notes
* Adam has talked with Roland.  The Readout App has some work to be done, and might be available in ~10 days.  Roland found an issue with adding an external library to the build, and he expects that we may see a similar problem with our addition of HighFive to our builds.  Roland has primarily focused on the FELIX readout, not on Trigger Primitive readout.  We believe that Roland is planning to fully convert to DAQ Suite 1.2.1 for the Readout App.  I may send a follow-up email to Roland asking about the type of data that is passed around inside the Readout App DAQProcess (maybe it's just a block of bytes).
* Adam is thinking about good ways to measure the performance of the HDF5 data-writing code.  He would like to have a realistic model for the data (e.g. the HDF5 Groups and DataSets within the files).  If anyone has good ideas on this, please send them around.
* I talked a little about our discussions with offline folks about the data format.  As part of this, Marco mentioned that ROOT 7 will support HDF5.  Adam mentioned that he doesn't like the model of a DAQ application, like the Readout App, writing ROOT files.
* Marco asked about the state of the `quick_start.sh` script.  Does it have all of the pieces necessary to set up a v1.2.1 environment.  We were not sure.  I will check and send a message on Slack.  
* We decided to **not** ask for the HighFive libraries to be moved from `products` to `products_dev` or for the setup of the `products_dev` area to be automatically added to the `setup_build_environment` script.
* Marco will create a _ddpdemo_ branch and try to convert the CMakeLists.txt to v1.2.1 and get _ddpdemo_ to build.  (Effectively upgrading to _daq-buildtools_ v1.2.1)
* Adam and Marco reminded us that we should change "event" to "TriggerRecord" in StorageKey, etc.  (After the meeting, Marco created a GitHub Issue for this.)

30-Oct-2020, First discussion of Sprint 3 possibilities, Kurt's notes
* Adam, Carlos, Marco, and Kurt
* We talked through the note notes that I prepared [here](https://github.com/DUNE-DAQ/ddpdemo/wiki/Thoughts-on-Sprint-3), and I added information to those notes based on what we discussed.
* Marco suggested that we mention some of the possibilities for Sprint 3, and the issues that affect them, in our talk at the DAQ General Meeting on Monday, and I will include that.
* We will meet next on Tuesday, 03-Nov, at 07:30/13:30/14:30.

27-Oct-2020, End-of-Sprint 2 meeting, Kurt's notes
* Adam, Carlos, Marco, and Kurt
* Notes from what I presented and what we discussed are [here](https://github.com/DUNE-DAQ/ddpdemo/files/5446507/DDPDemo_EndOfSprint2.pdf)
* A copy of the schedule that Phil and I sent to Dave Newbold is [here](https://github.com/DUNE-DAQ/ddpdemo/files/5446551/pbs-to-wbs.Phil.Kurt.Oct2020.w.Highlighting.pdf)
* We will take a couple of days off and meet again on Friday to start talking about Sprint 3

26-Oct-2020, Daily meeting, Kurt's notes
* We talked about the pending Pull Requests (UnitTestCleanup and MoreUnitTestCleanup).  We'll close the first, and Adam and Carlos will look at the second.  Once the second one is approved, we will call Sprint 2 done.
* Part of MoreUnitTestCleanup is to normalize all JSON config file parameter names to use underscores.  We don't yet have/use a consistent pattern for class data members names.  We should address that in a future Sprint.
* Carlos has found that the Clang compiler has some interesting tools to help with memory leak detection.  He will investigate this more.  Regarding memory monitoring, `getrusage` isn't very helpful, and looking at /proc/self/statm may be the best that we can do in code.

22-Oct-2020, Daily meeting, Kurt's notes
* We talked about the issues associated with converting the KeyedDataBlock interface to use `void*`.  Pairing `malloc` and `delete` is probably not recommended, so I will look into calling `new char[size]` in `HDF5DataStore::read()`.    We should plan on talking more about what is needed from this interface between Sprints.
* Adam asked about multi-threading.  We should discuss that, at some point, with a focus on a specific need or use case.
* Adam will look more into what Doxygen tags are available and appropriate, and check with John Freeman or others on where the results of the Doxygen documentation can be viewed.
* We talked about our desire for a memory leak unit test.  Carlos will look into how that might work.
* Both Adam and Carlos will look at the updates to the Wiki pages that I made, in particular the instructions for validating the deliverables from Sprint 2.

19-Oct-2020, Daily meeting, Kurt's notes
* We talked about Carlos' experience with the Style Guide 'lint' script.  He changed the places where we used `uint32_t` to `int`.  He will look into incorporating the Style Guide recommendations on indentation and open/close braces.
* Adam will look into using `void*` in `KeyedDataBlock` and casting that to a non-void data type when we interact with HighFive routines.
* Kurt will work on the _combiner_ and _generator_ apps.

16-Oct-2020, Daily meeting, Kurt's notes
* Adam will add an `isValid()` check to the `write()` method in `HDF5DataStore` on the `feature/Issue24_getAllKeys` branch.  Then, Carlos will check it and do the merge to `develop`.
* We talked about Carlos' findings with the `linter` script.
* We add some items to the list below (of things to work on), including Doxygen documentation, which Adam will work on
* Adam will look into whether a nice 'how much memory is the current process using' routine is available in C++

16-Oct-2020, Notes for Friday meeting

Ideas for some cleanup steps, in somewhat of priority order
* Doxygen documentation; update README file; create a Wiki page for 'how to validate Sprint 2'
* create a way to specify the storage type of HDF5DataSets (`typedef`, for now?), update the DataStore interface (KeyedDataBlock pointers, actually) to use `void*`, and add the `casts` between them
* update code formatting, etc based on style guide
* switch to enum for operationMode?
* 'normalize' unit tests
* move method definitions to *.cpp files?
* group StorageKey translation routines together?
* fix names ('disk' -> 'data')
* remove `unittest/tmp.tmp` (if not already done) and `include/ddpdemo/HDF5DataReader.hpp`
* convert some ERS debug messages to TRACE messages?

14-Oct-2020, Daily meeting, Kurt's notes
* Both Carlos and I have tested Adam's latest `write()` method changes, they look good, and Carlos has merged the `filenamePattern` branch into `develop` and closed PR #36.
* Carlos is working on the 'getFilename' utility method and has moved his `read()` method changes into HDF5DataStore (from HDF5DataReader).  And, he will continue with `read()` method changes.
* Adam will work on a unit test that tests writes and reads (without `getAllExistingKeys()`), and Kurt will work on `getAllExistingKeys()` after having merged Adam's latest changes into the `feature/Issue24_getAllKeys` branch.

13-Oct-2020, Daily meeting, Kurt's notes
* We talked about the implementation details of the file handling inside HDF5DataStore.  Adam will make changes in the `write()` method, and Carlos will work on a utility method for determining filenames&paths.

Notes for our Daily meeting on Tuesday:
* Some notes on goals, working backward in time, given that Sprint 2 would ideally finish this week (these clearly won't be able to all happen this week, so we should talk about how we can most efficiently get to the final integration of our different pieces [the Tuesday goal]):
  * at our Friday meeting, we go over the code cleanup: e.g. formatting according to the Style Guide, creating *.cpp files (as appropriate), anything else?
  * at our Thursday meeting, go over the changes to the interface to use `void *`, and to go over our choice of how we specify the HDF5DataStore type
  * at our Wednesday meeting, do the final review of the running of the `HDF5Write_test.cpp` and `HDF5WriteAndRead_test.cpp` unit tests and the running of the `data_generator_demo.json` and `data_combiner_demo.json` test configurations
  * at our Tuesday meeting, work through the final integration of our `write()`, `getAllExistingKeys()`, and `read()` functionality
* Can we commit to finishing Sprint 2 on Tuesday, October 20th?  This would make it 3 weeks long, instead of the desired 2 weeks.

12-Oct-2020, Daily meeting, Kurt's notes
* Adam's code for writeEvent and writeFragment is ready, so he will submit the next Pull Request.  There is a little cleanup that he wants to do first.  He mentioned a 2-d vector for keeping track of the events/fragments that he has in mind for future improvement.  We talked about a method to write all of the data to a single file, and we agreed that this should be added as a next step (after this PR).
* Adam demonstrated the creation of files with the new code, and showed us the EventID (Group) and GeoLoc (DataSet) structure inside the files.  Independent of that, he has created an ERS Issue for invalid Groups and started to use that in HDF5DataStore.
* We talked briefly about the KeyTranslator PR that was approved and merged earlier today.  I've included that code in my `getAllExistingKeys()` code, and Carlos will look into using parts of it in his `read()` code.
* Carlos will work on read-event and read-fragment functionality next.
* We agreed that it would be good to give an update on our progress at the Dataflow Working Group meeting this week.

09-Oct-2020, Daily meeting, Kurt's notes
* We talked about deleting branches in GitHub when Pull Requests are approved and the code is merged to `develop`.  I've turned that feature **off** in the _ddpdemo_ repo so that we can continue to use our branches for additional changes associated with given Issues.
* PR #33 was approved and merged, and PR #35 was created.  When #35 gets approved, I'd like to create another PR with my initial `getAllExistingKeys()` functionality.  Adam mentioned that his `write()` changes will likely be ready to go as the next PR after that.
* Adam is making good progress on adding _operational modes_ to the `write()` code.  He feels that the code is a little bit messy, with "if" statements.  We discussed moving forward with whatever he has now and thinking about different ways of handling the different modes in parallel and/or later.
* Carlos wants to look at the utilities that are available in KeyTranslator and will work on `read()` functionality for different _modes_.
* I'll let everyone know what my availability is for the daily meeting on Monday.  (Thanks for the offer to move the time.)

08-Oct-2020, Daily meeting, Kurt's notes
* Adam is working on translating the filename pattern to the name that should be used for each file, and working on writeEvent and writeFragment methods
* Carlos is almost ready to create Pull Request for the read() code. We talked about returning a KeyedDataBlock with a unique_ptr to the memory that he allocations in the read() method.
* I described the addition of the KeyTranslator class that I'm proposing.
* Our plan is for Carlos to submit a PR first for the read() code, then I will submit a PR for the KeyTranslator code
* Adam asked about a simpler way to configure the different HDF5 storage modes (all data in one file, event-based files, and fragment-based files).  After discussing this a little bit, we agreed to change the way that we specify the mode.
  * we will have an explicit "mode" parameter in the configuration
  * the filename_pattern config param will become a filename_prefix
  * we will move the creation of the "event%e_geo%g" part of the filename into the code
  * we can imagine a utility method that takes the relevant information and creates the fully-specified file path+name for us. This method would have knowledge of which StorageKey parameters to use in the filename.
  * here is a cleaned-up copy of the JSON config file that we worked on during our discussion:

```
$ cat binary_writer_demo.json 
{
  "queues": {
  },
  "modules": {
    "disk_writer": {
      "user_module_type": "BinaryWriter",
      "nFakeEvent": 5, 
      "nGeoLoc": 10, 
      "io_size":1048576,
      "waitBetweenSendsMsec": 1000,

      "data_store_parameters": {
        "data_store_module": "HDF5DataStore",
        "directory_path": ".",

        "filename_prefix": "demo",      # users have flexibility to specify other options like "np04_raw"
        "mode": "one-fragment-per-file" # other options would be "one-event-per-file" and "all-data-in-one-file"

        # with the "mode" parameter, we would move the specification of the "event%e_geo%g" part of
        # the filename into our code.
        #
        # And given that, we can imagine a utility function like the following:
        #  std::string getFilePath(directoryPath, filenamePrefix, operationalMode, StorageKey)
        #
        # This function would have the intelligence to know which StorageKey parameters we are current
        # using in our filenames.  At the moment, that is EventID, and GeoLocation.  That may change later.
      }
    }
  },
  "commands": {
    "start": [ "disk_writer" ],
    "stop": [ "disk_writer" ]
  }
}
```

07-Oct-2020, Daily meeting, Kurt's notes
* Carlos ran into problems using the latest/greatest build instructions. Alessandro recommended that we stay with the v1.1.0 instructions, and that makes sense (we likely prefer stability in the build tools and _appfwk_ code).
* Carlos had troubles with an HDF5 file that had empty DataSets.  [We believe that this turned out to be a little bug in the new `HDF5DataStore::write()` code in which non-existent Groups/DataSets were created but not always populated.]
* Adam implemented the directory path trailing slash change that we talked about yesterday on Slack (code robust against its presence or absence) and is choosing to keep the hard-coded appending of the ".hdf5" suffix in the code.
* I mentioned my initial work on the HDF5KeyTranslator class.
* After the meeting, I will approve Adam's 'writer' PullRequest and merge that code to the `develop` branch.

06-Oct-2020, Daily meeting

05-Oct-2020, Daily meeting, Kurt's notes
* Carlos is working on an HDF5DataReader class, in which he will work out how to implement reads.  (We will want to merge this into HDF5DataStore, when the time is right.)  And, he is looking at the HighFive classes.
* Adam is working on the `write()` method and is having a little trouble writing multiple DataSets within one Group.  He is focusing on event-based HDF5 files at the moment.
* I mentioned my question about zero-padding the EventID that is used as the top-level group in our HDF5 files (easier for people to understand when "11" is displayed after "2", rather than before).  And, my question about the HDF5 file open flags (I needed to remove the Truncate flag).  
* After some discussion, I withdrew my second question somewhat, because there will likely need to be file open & close calls in the write and read methods.  This is based on the fact that our initial user code will look like the following:

```
GeneratorDemo:

<create the HDF5Datastore>
// something like "DataStore ds = new HDF5DataStore(<args>)"

loop
  - create a new fake fragment 
  - write that one fragment with something like "ds->write(keyedDataBlock)"
endloop

// We won't have a way to indicate that files should be opened or closed via the DataStore interface, so the HDF5DataStore write (and read) methods will need to take care of that.
```

* As part this discussion, we talked about future `write()` methods that will take more than one fragment as an argument and can do efficient things with the writing. 
   * e.g. `write(std::vector<KeyedDataBlock>)` and `write(std::map<EventID, std::vector<KeyedDataBlock>>)`
* As a reminder, the DataStore interface doesn't have any methods that say "open/close a file now" because someday we might have a RootDataStore or an ObjectStore_DataStore, and those implementation classes will likely have very different ideas on file handling.

02-Oct-2020, Daily meeting, Kurt's notes
* Branch names - descriptive is good, but we don't have a standard pattern that we're using
* Carlos and I talked about our read() and getAllExistingKeys() work - we have branches on which we're starting to put changes; we agreed that we would start with reading in demo.hdf5 file from Sprint 1
* Carlos has looked through Brett's "void*" email and is thinking about ways that we might change KeyedDataBlock
* We talked a bit about incorporating existing, independent development.  A balance between defining (and explaining) the need and learning about the features of an external package seems best ("in manageable-sized steps" would be my addition).

01-Oct-2020, Daily meeting

30-Sep-2020, Daily meeting

29-Sep-2020, Daily meeting

28-Sep-2020, Sprint 2 Planning meeting, Kurt's notes
* Carlos and Kurt talked through [these slides](https://github.com/DUNE-DAQ/ddpdemo/files/5298743/ddpdemo_Sprint2_ThirdDiscussion.pdf).
* We will think more about the design, send questions on Slack, and talk with Adam on Tuesday.

25-Sep-2020, Sprint 2 Planning meeting, Kurt's notes
* Please see [the PDF of the slides and notes from our discussion](https://github.com/DUNE-DAQ/ddpdemo/files/5283330/ddpdemo_Sprint2_SecondDiscussion.pdf).  Unfortunately, these are a little scattered, and I haven't made a good distinction between what was prepared beforehand and what was added during the meeting.  So, they are included mainly as an internal reference.
* Adam suggested, and we all agreed, that it is worthwhile to continue the planning discussions for at least one more meeting so that we have a good basis of understanding for what we choose to work on in Sprint 2.
* To give a sense of what we've discussed and decided upon so far, I'll copy a snippet of text from the slides that we used today:
  * "Thinking about a possible longer-term model of reading data out of an ObjectStore and writing it to HDF5 files makes me think that we should have 2 HDF5DataStore instances in the CombinerDemo that we are thinking about, that those two instances would deal with the input and output files in two separate directories, the getExistingKeys() method would return identical results whether a directory has N files with one fragment per file or 1 file with all N fragments stored in the same ‘event’ file, and we need some way to specify to the HDF5DataStore::write() method how to package the data (e.g. all N fragments in one ‘event’ file)."

24-Sep-2020, Sprint 2 Planning meeting, Kurt's notes
* Please see [the PDF of the slides and notes from our discussion](https://github.com/DUNE-DAQ/ddpdemo/files/5283351/ddpdemo_Sprint2_InitialDiscussion.pdf).

23-Sep-2020, Sprint 1 Retrospective meeting, Kurt's notes
* Please see [the PDF of the slides and notes from our discussion](https://github.com/DUNE-DAQ/ddpdemo/files/5268694/DDPDemo_Sprint1_RetrospectiveNotes_KAB_23Sep2020.pdf).

22-Sep-2020, Daily meeting, Kurt's notes
* Adam has looked into the _HighFive::write_raw()_ method, and that does seem to be the right one to use.  We agreed to stick with _char*_ for the write interface method, for now, in the interest of finishing things up.  And, to stay with the generation of incrementing integers in SimpleDiskWriter.  Adam will change _HDF5DataStore::write()_ to use _HighFive::write_raw()_.
* Carlos has recovered from a messed-up shell environment (actually _screen_), in which he couldn't build.  He expects to finish the two unit tests that we want to include in this Sprint in the next 24 hours.

21-Sep-2020, Daily meeting, Kurt's notes
* Adam changed the _DataStore::write()_ interface to use _char*_ instead of _uint8_t*_ based on his prior experience.  And, changed SimpleDiskWriter to write a block of 10k bytes filled with 'X's.  The latest HDF5DataStore code is on the _HDF5_layer_ branch.

18-Sep-2020, Daily meeting, Kurt's notes
* Adam has spent some time looking into memset and std::fill; these may be useful later. (There is already some code in SimpleDiskWriter.cpp to populate the fake event data with incrementing integers.)
* Adam asked if Brett's ZIO email and pointers were in the spirit of traditional event building.  I wasn't sure, but I will take a look.  (My initial guess is that they are more in the spirit of having a Broker process in front of HDF5 files.)
* We talked briefly about the next Sprint [adding more developers? (not yet); more opportunities for parallel work].
* I offered to help with the HDF5DataStore class, if needed.
* Carlos was unable to attend, but hopes to make progress on the unit tests by the Monday daily meeting.

17-Sep-2020, Daily meeting, Kurt's notes
* We talked briefly about the feedback from the presentation at the DFWG meeting yesterday.  It was pointed out that the source/sink classes were felt to *not* be needed (I added a note to the summary below), and it was asked whether we have received feedback from Alessandro (not yet, I will ask).
* Adam asked about traditional event building vs. distributed file writing.  Both are still on the table, but clearly, we're investigating the latter quite seriously with the demos that we are working on.
* Adam has thought about the big picture and suggested a realistic demo
  * this would include components like the following:
    * an app that would write out fake data fragments in a simple format, e.g. binary.  This app would mimic the behavior of an Upstream DAQ readout app, and it could be written in Python (a file generator Python script).
    * a Dispatcher or EventBuilder app that would read in the various fragments and write out a fully-assembled event in HDF5.
  * We should definitely include this in our plans.  We talked about the possibility of creating a BinaryFileDataStore class to handle in the reading of the fragments and the desire to have a `read()` method in the existing HDF5DataStore class for a couple of reasons: for completeness, and because the DataStore interface will require it (since we expect that the `read()` method in the DataStore interface will be pure virtual, which will require that all child classes implement it).
* Carlos is finding the Boost unit test framework to be more complicated than expected, but he still expects to have sample unit tests soon.
* Adam talked a little bit about the code that he will write next in the HDF5DataStore, and I sent him an example of writing from a memory block to an HDF5 DataSet using a HighFive routine.
* I said that I would ask Brett for the link to ZIO that he mentioned yesterday (he sent that info in the meantime).
* I will create more 'Product Backlog' and 'Sprint Planning' cards on our Scrum Board to help us organize the information and tasks that we can consider for the next Sprint.


16-Sep-2020, Stakeholder Presentation at DFWG meeting, Kurt's notes
* Here's a link to the Indico agenda page that has the presentation (which was re-uploaded with comments after the meeting):  [https://indico.fnal.gov/event/45617](https://indico.fnal.gov/event/45617)
* Listeners didn't immediately understand what I was talking about regarding an "interface" to different storage technologies.  I/we simply meant a **software** interface that would allow a single software entity to talk to a single storage &lt;unit&gt; while allowing different technologies to be selected at configuration time.  Listeners wondered whether we were talking about a broker that would support multi-threaded or multi-process access to a single data storage &lt;unit&gt; (e.g. a single HDF5 file, which is not thread-safe without doing some work).  It probably would have been helpful to have some diagrams that showed different use cases.  For example,
  * a single DAQProcess with 2 DAQModules, each talking to different storage &lt;units&gt; (e.g. different HDF5 files)
  * a single DAQProcess with 2 DAQModules, both of which talking to the same storage &lt;unit&gt; and therefore needing some sort of Broker DAQProcess to manage the access to the storage &lt;unit&gt;
  * two DAQProcesses, each with a single DAQModule, both of which need to access the same storage &lt;unit&gt;, and therefor need some sort of Broker process to manage that access
  * these use cases could have been used to demonstrate that the same software interface would be used in all of them at the point where the DAQModules or Brokers talk to separate storage &lt;units&gt;.
* When we talked about the simple interface for specifying a location in memory to be written to storage, Brett recommended that we consider code generation for handling the serialization that will be needed in the software layer(s) on top of the simple _write bytes_ layer. He recommended that the DAQ software development use a common serialization scheme.  He volunteered to help with serialization in this demo work, when we get to that point.
* When we talked about the ability for the _KeyedDataStore_ to handle both owned and un-owned memory, it was pointed out that maybe we are making this more complicated than it needs to be.  We should look into whether simply copying the data (and therefore making the KeyedDataStore interface and implementation simpler) would be sufficiently performant.
* In response to our question about whether DataStore wrapper classes are needed for read and write operations (similar to the DAQSource and DAQSink classes for Queue in _appfwk_), John Freeman voted no, and there weren't any other comments from the group.

16-Sep-2020, Daily meeting, Kurt's notes
* Adam mentioned that he made a change to the HDF5DataStore class to move the passing of the configuration parameters into constructor arguments, as we discussed yesterday on Slack.  He will work on writing the data to the HDF5 file next.
* Carlos has made progress on the unit tests and will commit those and create a pull request when he has a chance.
* We talked a bit about the draft slides that I prepared for the DFWG meeting later today.  Carlos and Adam suggested that I mention that they are finding the development process a good way to learn about the _appfwk_ and other aspects of the DUNE DAQ SW environment.
* In response to questions from me, Adam proposed that we finish Sprint 1 this Friday and that we talk tomorrow about what the goals of the second Sprint should be (once we've heard feedback at the DFWG meeting during my presentation).  It seemed reasonable to the three of us that we might start the second Sprint next week.
* [A thought after the meeting - it would be good to have instructions on the Wiki page for checking out and running the result of Sprint 1, so that anyone can try it out, if they want.]

15-Sep-2020, Daily meeting, Kurt's notes
* Adam has a preliminary HDF5DataStore class that writes a dummy value to an HDF5 Attribute in a file with a hard-coded path.  We talked about writing the fake data to an HDF5 DataSet, to match what was done with the protoDUNE SP long-readout-window data.  He will continue filling in the details of this class, including fetching the file path and filename pattern from JSON configuration parameters.
* Carlos is learning about the Boost unit test framework and will work on an example unit once he is ready.
* I've worked on draft slides for the presentation of our _ddpdemo_ work at the DFWG meeting tomorrow.  I'll send around a preliminary copy for comments.

14-Sep-2020, Daily meeting, Kurt's notes
* Adam mentioned that he also was unsuccessful in his attempts to include the HighFive library in our _ddpdemo_ builds.  I will ask Pengfei and John about this, and then Adam will work on the HDF5DataStore class.
* I described a little about Carlos' and my discussion about ERS/TRACE messages, and Adam asked about keeping both types in the code.  That is desirable, in my opinion, to demonstrate how each type works.
* I also described a little about my idea for a set of cooperating demo apps that write several HDF5 data files, read them in, and write out a single file.
* We talked about the possibility of a presentation at this week's Dataflow working group meeting, in the spirit of a stakeholders meeting.  Adam liked this idea.  I will work on the slides.

11-Sep-2020, Daily meeting, Kurt's notes
* Carlos asked about the difference between ERS and TRACE messages.  I explained about the 'logging' and 'debugging' focus of each.
* We talked a little about different types of tests.  Carlos will look at some unit tests for ddpdemo.
* The build environment was broken at the time of the meeting.  I talked with Pengfei, and learned that we need to add the following line to our setup_build_environment script:
  * `. /cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products_dev/setup`
* Once the build environment is working again, the Pull Request for feature/Issue7_DataStore will be ready to review.  I added a simple DataStore implementation to verify that the interface class compiles.

10-Sep-2020, Daily meeting, Kurt's notes
* Adam described his StorageKey class; I described the KeyedDataBlock class
* We agreed that we will merge the code that we have created so far into the _develop_ branch.  We will use the Pull Request model.  Adam will move the StorageKey header file to the include/ddpdemo directory and then create the PR.  Carlos will look at the changes, approve the PR, and merge the code to _develop_.  Then, I will pull the StorageKey class into the _feature/Issue5_DataBlock_ branch, test the changes, create a PR, and Carlos will verify, approve, and merge.  Ditto for the creation of the DataStore class on the _feature/Issue7_DataStore_ branch.
* We will talk tomorrow about the next step, the HDF5DataStore class.

09-Sep-2020, Daily meeting, Kurt's notes
* Adam and Carlos were successful in creating a software working area and building the initial _ddpdemo_ code.
* It was noted that working in parallel is a little hard at this point because so many of the tasks are related.  Hopefully, that will become less of an issue as we get beyond the first simple demo.
* We talked a bit about what the "storage key" will be used for.  (For example, creating the Group & Dataset names in an HDF5 file.)
* Adam will work on the "storage key" (Issue #4)
* Kurt will work on the "data container" and "data storage interface (Issues #5 and #7)
* Carlos will work on unit tests for these basic classes (Issue #8)
* We agreed to use git branches for our work.

08-Sep-2020, Sprint 1 Planning, Kurt's notes
* 07:30-07:55 CDT; attending: Adam, Carlos, Kurt
* Adam asked about HDF5 library. The three of us are most familiar with HighFive. Pengfei has offered to create a UPS product for that.  In addition, I will check with Fermilab SciSoft people to learn what is available from them.
* Carlos asked about GitHub vs. GitLab. I'm not sure why GitHub was chosen. There is a recent talk from Pengfei about Continuous Integration plans here:  [https://indico.fnal.gov/event/45266](https://indico.fnal.gov/event/45266)
* I proposed, and I believe that Adam and Carlos accepted, that we treat the simple DiskWriterDemo (Issue #2) as the goal of the first Sprint.
* We agreed that I should take Issue #3 to fill in the basic structure of the code.
  * As part of that, I will create a Wiki page that describes how to create a software work area, build the new code, and run it
  * I will update Issue #3 with progress reports and a summary when I feel that it is complete
* We talked a bit about the Scrum Board
  * I may move Issue #3 to the Done column when I feel that that Issue is finished
  * I will create an Issue Label (or two) to indicated whether Tasks in the Sprint Planning column are ready to be worked on 
