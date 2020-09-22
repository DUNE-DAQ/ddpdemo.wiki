***DRAFT***


22-Sep-2020, Kurt: This page is intended to provide the instructions that will allow anyone to validate the deliverable(s) that we produced in our first Sprint working on the _ddpdemo_.  

The deliverables are the following:
* a simple application (based on the DUNE DAQ _appfwk_) that periodically generates fake data and writes it to an HDF5 file (the `DiskWriterDemo`)
* the unit tests that verify the behavior of several of the classes that are used in the `DiskWriterDemo`

The instructions for setting up a software area to run the `DiskWriterDemo` are very similar to the [Installing and Running](https://github.com/DUNE-DAQ/ddpdemo/wiki/Installing-and-Running) instructions for this project and borrow heavily from the instructions for [Compiling and Running the appfwk](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running).

Here are the steps for creating the software area and building the code:

* log into a computer that has access to `/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products`, such as one of the lxplus nodes
* create a fresh directory to serve as your software work area
* `cd <MyTopDir>`
* `curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/develop/bin/quick-start.sh`
* `chmod +x quick-start.sh`
* `./quick-start.sh`
* `. ./setup_build_environment`  # Only needs to be done once in a given shell
* `./build_daq_software.sh --install`
* `git clone https://github.com/DUNE-DAQ/ddpdemo.git`
* `. ./setup_build_environment`  # Only needs to be done once in a given shell
* `./build_daq_software.sh --pkgname ddpdemo`

Here are the steps for running the `DiskWriterDemo`:

* `. ./setup_runtime_environment`
* `daq_application -c QueryResponseCommandFacility -j ddpdemo/test/disk_writer_demo.json`
  * enter commands `configure`, `start`, `stop`, and `quit`

To validate the data that was written to the HDF5 file, you can run `h5dump demo.hdf5` from `<MyTopDir>` and check that there are N top-level Groups with names 1..N (where N is the number of fake events that were created between the times that you commanded the application to `start` and `stop`.

To enable and view TRACE messages:
* `export TRACE_FILE=<MyTopDir>/log/<username>_dunedaq.trace`
* run the application to get the TRACE names populated in the TRACE buffer, if needed
* `tlvls` to view the available TRACE names and their currently enabled levels
* `tonM -n <TRACE_NAME> <level>` to enable a desired level (e.g. `tonM -n SimpleDiskWriter 15`)
* re-run the application to get the TRACE messages stored in the TRACE buffer
* `tshow | tdelta -ct 1` to view the TRACE messages (in reverse order, with human-readable timestamps)