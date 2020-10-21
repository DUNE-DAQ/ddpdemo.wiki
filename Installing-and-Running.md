Here are instructions for creating a software work area, including this repo, and building and running what we have so far.  They are current as of 21-Oct-2020 and are directed toward _ddpdemo_ Sprint 2 and DUNE DAQ Suite v1.1.

* follow the instructions on the [Compiling and running under v1.1.0 page](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running-under-v1.1.0).  Specifically, the commands that you want are the following:
  * log into a computer that has access to `/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products`, such as one of the lxplus nodes
  * create a fresh directory to serve as your software work area
  * `cd <MyTopDir>`
  * `curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/v1.1.0/bin/quick-start.sh`
  * `sed -i -r 's/edits_check=true/edits_check=false/g' quick-start.sh # Since we're not using quick-start.sh from the head of develop`
  * `chmod +x quick-start.sh`
  * `./quick-start.sh`
  * add the following lines to the `setup_build_environment` script that has been generated in <MyTopDir>:
```
7a8
. /cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products_dev/setup
29a31,32
setup highfive v2_2_2 -q e19:prof
setup_returns=$setup_returns"$? "
```
* &lt;continuing with the initial commands&gt;
  * `. ./setup_build_environment`  # Only needs to be done once in a given shell
  * `./build_daq_software.sh --install`
* `git clone https://github.com/DUNE-DAQ/ddpdemo.git`
* `. ./setup_build_environment`  # Only needs to be done once in a given shell
* `./build_daq_software.sh --pkgname ddpdemo`
* `cp daq-buildtools/scripts/setup_runtime_environment .`
* `. ./setup_runtime_environment`
* `daq_application -c QueryResponseCommandFacility -j ddpdemo/test/disk_writer_demo.json`
  * enter commands `configure`, `start`, `stop`, and `quit`

To enable and view TRACE messages:
* `export TRACE_FILE=<MyTopDir>/log/<username>_dunedaq.trace`
* run the application to get the TRACE names populated in the TRACE buffer, if needed
* `tlvls` to view the available TRACE names and their currently enabled levels
* `tonM -n <TRACE_NAME> <level>` to enable a desired level (e.g. `tonM -n SimpleDiskWriter 15`)
* re-run the application to get the TRACE messages stored in the TRACE buffer
* `tshow | tdelta -ct 1` to view the TRACE messages (in reverse order, with human-readable timestamps)
