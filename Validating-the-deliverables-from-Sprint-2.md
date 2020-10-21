_**Draft!  Work in progress...**_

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

***

All of the information below here needs updated.

***


The instructions for setting up a software area to run the `DiskWriterDemo` are very similar to the [Installing and Running](https://github.com/DUNE-DAQ/ddpdemo/wiki/Installing-and-Running) instructions for this project and borrow heavily from the instructions for [Compiling and Running appfwk v1.1.0](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running-under-v1.1.0), but they have a couple of extra steps and are explicitly listed below for easy reference.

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






The instructions for setting up a software area to run the `DataCombinerDemo` are very similar to the [Installing and Running](https://github.com/DUNE-DAQ/ddpdemo/wiki/Installing-and-Running) instructions for this project and borrow heavily from the instructions for [Compiling and Running the appfwk](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running), but they have a couple of extra steps and are explicitly listed below for easy reference.

Here are the steps for creating the software area and building the code:

* log into a computer that has access to `/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products`, such as one of the lxplus nodes
* create a fresh directory to serve as your software work area
* `cd <MyTopDir>`
* `curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/develop/bin/quick-start.sh`
* `chmod +x quick-start.sh`
* `./quick-start.sh`
* **Important note**: add the following lines to the `setup_build_environment` script that has been generated in `<MyTopDir>`:

<pre>
7a8
> . /cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products_dev/setup
30a32,34
> setup highfive v2_2_2 -q e19:prof
> setup_returns=$setup_returns"$? "
>
</pre>

* `. ./setup_build_environment`  # Only needs to be done once in a given shell
* `./build_daq_software.sh --install`
* `git clone https://github.com/DUNE-DAQ/ddpdemo.git`
* `. ./setup_build_environment`  # Only needs to be done once in a given shell
* `./build_daq_software.sh --pkgname ddpdemo`

Here are the steps for running the `DiskWriterDemo`:

* `. ./setup_runtime_environment`
* `daq_application -c QueryResponseCommandFacility -j ddpdemo/test/disk_writer_demo.json`
  * enter commands `configure`, `start`, `stop`, and `quit`

To validate the data that was written to the HDF5 file, you can run `h5dump demo.hdf5` from `<MyTopDir>` and check that there are N top-level DataSets with names 1..N (where N is the number of fake events that were created between the times that you commanded the application to `start` and `stop`).  Each of these DataSets should have `4 times M` bytes (default of 20), where M is the configured number of `nIntsPerFakeEvent` in `ddpdemo/test/disk_writer_demo.json`.  Looking at the data within the DataSets, the first byte in the first fake event should have value `1`, and every fourth byte after that should have the next integer in an incrementing set (2, 3, etc.)

To run the unit tests, you can use `./build_daq_software.sh --pkgname ddpdemo --unittest` from `<MyTopDir>` and verify that all tests pass.

For reference, if you run the DiskWriterDemo and happen to give it a `start` command without first executing a `configure` command, the program will abort with a message that suggests that you should run `configure` first.  Related to this, we've found that a sequence of commands like `configure`, `start`, `stop`, `start` will cause a crash, and this problem will be investigated and fixed in the next Sprint.