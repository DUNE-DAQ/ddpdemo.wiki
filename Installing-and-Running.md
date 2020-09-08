Here are instructions for creating a software work area, including this repo, and building and running what we have so far:
* follow the instructions on the [Compiling and Running page](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running).  Specifically, the commands that you want are the following:
  * log into a computer that has access to `/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products`, such as one of the lxplus nodes
  * create a fresh directory to serve as your software work area
  * `cd <work_area>`
  * `curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/develop/bin/quick-start.sh`
  * `chmod +x quick-start.sh`
  * `./quick-start.sh`
  * `. ./setup_build_environment`  # Only needs to be done once in a given shell
  * `./build_daq_software.sh --install`
* `git clone https://github.com/DUNE-DAQ/ddpdemo.git`
* `. ./setup_build_environment`  # Only needs to be done once in a given shell
* `./build_daq_software.sh --pkgname ddpdemo`
* `. ./setup_runtime_environment`
* `daq_application -c QueryResponseCommandFacility -j build/ddpdemo/test/disk_writer_demo.json`
  * enter commands like `configure`, `start`, `stop`, and `quit`
