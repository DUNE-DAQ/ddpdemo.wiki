21-Oct-2020, Kurt, Adam, and Carlos - This page is intended to provide the instructions that will allow anyone to validate the deliverables that we produced in our second Sprint working on the _ddpdemo_.  

The deliverables for Sprint 2 were the following:
* applications that demonstrate
  * the creation of fragment-based HDF5 data files (the `DataGeneratorDemo`)
  * the combining of the fragments into event-based HDF5 files (the `DataCombinerDemo`)
* unit tests that validate the reading and writing of data in HDF5 files with various types of data packaging (different _operationModes_)

<details><summary>Background information on the deliverables (expand to view)</summary>

***

As we have described in some of our presentations, in our _ddpdemo_ work, we are initially focusing on the _Packager_ aspects of the 'Data Dispatcher and Packager Demo'.  The idea is to understand how to write data in one or more well-defined formats and packaging schemes for transfer to offline.

As part of this work, we realized that a useful way to demonstrate the ability to handle different packaging schemes is to transform data from one scheme to another.  So, the deliverables that we chose for Sprint 2 take data from files that are fragment-based and convert them into files that are event-based.  In these demos, an HDF5 file format is used for both the fragment- and event-based files.
These choices allowed us to develop some of the concepts and initial implementations that we will use for the packaging of the data to be sent to offline and provided a simple demonstration of a distributed file-based event building model.

***

</details>

The instructions for setting up a software area to run these demos are very similar to the [Installing and Running](https://github.com/DUNE-DAQ/ddpdemo/wiki/Installing-and-Running) instructions for this project and borrow heavily from the instructions for [Compiling and Running appfwk v1.1.0](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running-under-v1.1.0), but they have a couple of extra steps and are explicitly listed below for easy reference.

Here are the steps for creating the software area and building the code:

* log into a computer that has access to `/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products`, such as one of the lxplus nodes
* create a fresh directory to serve as your software work area
* `cd <MyTopDir>`
* `curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/v1.1.0/bin/quick-start.sh`
* `sed -i -r 's/edits_check=true/edits_check=false/g' quick-start.sh # Since we're not using quick-start.sh from the head of develop`
* `chmod +x quick-start.sh`
* `./quick-start.sh`
* **Important note**: add the following lines to the `setup_build_environment` script that has been generated in `<MyTopDir>`:

<pre>
7a8
> . /cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products_dev/setup
29a31,32
> setup highfive v2_2_2 -q e19:prof
> setup_returns=$setup_returns"$? "
>
</pre>

* `. ./setup_build_environment`  # Only needs to be done once in a given shell
* `./build_daq_software.sh --install`
* `git clone https://github.com/DUNE-DAQ/ddpdemo.git`
* `. ./setup_build_environment`  # Only needs to be done once in a given shell
* `./build_daq_software.sh --pkgname ddpdemo`

Here are the steps for running the `DataGeneratorDemo` and the `DataCombinerDemo`:

* `cp daq-buildtools/scripts/setup_runtime_environment .`
* `. ./setup_runtime_environment`
* `daq_application -c QueryResponseCommandFacility -j ddpdemo/test/data_generator_demo.json`
  * enter `configure`
  * enter `start`
  * wait several seconds
  * enter `stop` (Note the number number of fake events that were generated.  This is printed out in a message after the "stop")
  * enter `quit`
* note that you now have several HDF5 data files in your current directory with names like `demo_run20201019_event_X_geoID_Y.hdf5`
* `daq_application -c QueryResponseCommandFacility -j ddpdemo/test/data_combiner_demo.json`
  * enter `configure`
  * enter `start`
  * wait for 5-10 seconds
  * enter `stop`
  * enter `quit`
* note that you now have _additional_ HDF5 data files in your current directory with names like `demo_run20201019_event_X.hdf5`

To validate the output of the demos, you can use the following steps:
* list the files in your current working directory.  You should see N * 5 files with names like `demo_run20201020_event_X_geoID_Y.hdf5` and N files with names like `demo_run20201020_event_X.hdf5` (where N is the number of events that you generated with the data generator.
* list the contents of the files with the `h5dump` command.  For example,
  * `h5dump -H demo_run20201019_event_1_geoID_0.hdf5` should show a single DataSet with name "0" within a single Group named "1"
  * `h5dump -H demo_run20201019_event_1.hdf5` should show ten DataSets with names "0" -- "9" within a single Group named "1"
  * `h5dump demo_run20201019_event_1_geoID_0.hdf5` should show a value of `88` for each data elements in the DataSet (`88` corresponds to the ASCII character 'X')

To run the unit tests, you can use `./build_daq_software.sh --pkgname ddpdemo --unittest` from `<MyTopDir>` and verify that all tests pass.
