22-Sep-2020, Kurt, Adam, and Carlos - This page is intended to provide the instructions that will allow anyone to validate the deliverables that we produced in our first Sprint working on the _ddpdemo_.  
[21-Oct-2020, updated to specifically use _daq-buildtools_, etc. v1.1.0.]

The deliverables were the following:
* a simple application (based on the DUNE DAQ _appfwk_) that periodically generates fake data and writes it to an HDF5 file (the `DiskWriterDemo`)
* an example unit test that verifies the behavior of one of the classes that are used in the `DiskWriterDemo`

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

Here are the steps for running the `DiskWriterDemo`:

* `cp daq-buildtools/scripts/setup_runtime_environment .`
* `. ./setup_runtime_environment`
* `daq_application -c QueryResponseCommandFacility -j ddpdemo/test/disk_writer_demo.json`
  * enter commands `configure`, `start`, `stop`, and `quit`

To validate the data that was written to the HDF5 file, you can run `h5dump demo_all_events.hdf5` from `<MyTopDir>` and check that there are N top-level Groups with names 1..N (where N is the number of fake events that were created between the times that you commanded the application to `start` and `stop`), and one DataSet within each Group named "101".  Each of these DataSets should have `4 times M` bytes (default of 20), where M is the configured number of `nIntsPerFakeEvent` in `ddpdemo/test/disk_writer_demo.json`.  Looking at the data within the DataSets, the first byte in the first fake event should have value `1`, and every fourth byte after that should have the next integer in an incrementing set (2, 3, etc.)

To run the unit tests, you can use `./build_daq_software.sh --pkgname ddpdemo --unittest` from `<MyTopDir>` and verify that all tests pass.

For reference, if you run the DiskWriterDemo and happen to give it a `start` command without first executing a `configure` command, the program will abort with a message that suggests that you should run `configure` first.  Also, if you want to re-run the demo, you'll need to delete the existing `demo_all_events.hdf5` file, otherwise the application will crash when it tries to overwrite an existing event #1.
