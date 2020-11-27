27-Oct-2020, KAB:  here are some notes/thoughts on converting the _ddpdemo_ package to be compatible with v1.2.1 of the DAQ Software Suite.

Some references:
* Brett's [DAQ Object Schema](https://brettviren.github.io/moo/dunedaq-appfwk-schema.html) and [Command 'repl'](https://brettviren.github.io/dune-daq-repl/ddrepl.html) pages.  And, the [moo top-level page](https://brettviren.github.io/moo/).  Also, [https://brettviren.github.io/moo/moo.html](https://brettviren.github.io/moo/moo.html)
* John's instructions for [creating a new package under v1.2.1](https://github.com/DUNE-DAQ/appfwk/wiki/Creating-a-new-package-under-v1.2.1), especially the section on switching an existing package from DBT v1.1.0 to v1.2.1.

It seems like there are several parts to converting the _ddpdemo_ software to v1.2.1 of the DAQ SW Suite:
1. updating the package to use new _daq-buildtools_
   1. Is this just converting the top-level CMakeLists.txt file?
   1. I suspect that it also include moving files to different directories.  For example, 
      1. src --> plugins
1. updating the package to use the new configuration and command model

Here are some guesses for what needs to be done (none of this has been confirmed; I'll work on testing these steps next)
* move the classes that derive from `DAQModule` from the `src` subdir to a new `plugins` subdir (5 *.hpp files plus 5 *.cpp files)
* move `ddpdemoConfig.cmake.in` into a `cmake` subdirectory
* create a subdirectory called &lt;to be determined&gt; underneath `include/ddpdemo` and create `Nljs.hpp` and `Structs.hpp` files in it
  * Actually, I'm starting to believe that these files get generated in the next step...
* create a `schema` subdirectory under &lt;MyTopDir&gt; and create a `generate.sh` script within it
  * also, create the analogues of `listrev-job.jsonnet`, `listrev-rdlg-make.jsonnet`, and `listrev-rdlg-schema.jsonnet` (from `listrev/schema`).  I suspect that we'll need to create a set of those for each one of our demo apps.
  * run the `generate.sh` script to create the `include/ddpdemo/<TBD>/` files that define/declare the C++ structs and JSON objects that we'll used in our code.  It may also create the *.json file(s) in the `schema` subdir, but I need to check that.
  * modify our DAQModules to make use of those generated Struct and Nljs C++ entities.
  * looking at the _appfwk_ config files, I see that the ones associated with plugins are being stored in _appfwk/test/include/appfwk/fd[c|p]_
* update the CMakeLists.txt file to use v1.2.1-style build commands

I've learned that the FileCommand processor runs through all of the commands in a JSON file quickly.  So, if we want delay between them, then we need to create separate JSON files.  Maybe we can group `init`, `config`, and `start`, but we'll definitely want a separate JSON file for `stop`.

With the five different demo apps in _ddpdemo_, I suspect that we will end up with at least 10 *-job.jsonnet files.  One question is whether to put the resulting JSON files in separate subdirectories, and if so, where those should go and what they should be named.

Something to remember to add to the introduction to the cookbook steps:  commands and the data that goes with them is tied together in the v1.2.1 command/config model.  For the _conf_ command (configure), the data is the configuration of the DAQProcess and (later) whatever hardware it is responsible for.  For the _start_ command, the data is currently the run number.
My sense is that this close link between command and configuration is important to understand.  And, I suspect that I should stop thinking about it as 'configuration'.  It's the data that is needed by the DAQProcess and/or DAQModule when the specific command is executed.
* It would also be good to include a section in the instructions that talk about how one makes changes to a configuration _value_ at runtime, for example.  Can that be done locally in a generated JSON file?  Or does one have to regenerate the JSON from JSONNET?

[to-do: make a simple flow chart of jsonnet file(s) to generated file(s)]

```
appfwk/schema/*.hpp.j2                \
appfwk/scheme/appfwk-cmd-make.jsonnet | ?-> 'moo compile' ?-> listrev/schema/listrev-job.json
listrev/schema/listrev-job.jsonnet    /
  (listrev-rdlg-make.jsonnet)        /
```

```
                                                                / listrev/include/listrev/rdlg/Struct.hpp
listrev/schema/listrev-rdlg-schema.jsonnet ?-> generate.sh ?->  | listrev/include/listrev/rdlg/Nljs.hpp
                                                                \
```

Files in the _listrev_ repo, and my guesses as to their origin:

```
./cmake:
-rw-r--r--. 1 biery zh  679 Oct 27 19:53 listrevConfig.cmake.in

./include/listrev/rdlg:
-rw-r--r--. 1 biery zh 1067 Oct 27 19:53 Nljs.hpp  <-- Derived
-rw-r--r--. 1 biery zh  778 Oct 27 19:53 Structs.hpp  <-- Derived

./plugins:
-rw-r--r--. 1 biery zh 1129 Oct 27 19:53 CommonIssues.hpp  <-- all of these are "source"
-rw-r--r--. 1 biery zh 5126 Oct 27 19:53 ListReverser.cpp
-rw-r--r--. 1 biery zh 2142 Oct 27 19:53 ListReverser.hpp
-rw-r--r--. 1 biery zh 6187 Oct 27 19:53 RandomDataListGenerator.cpp
-rw-r--r--. 1 biery zh 2678 Oct 27 19:53 RandomDataListGenerator.hpp
-rw-r--r--. 1 biery zh 6291 Oct 27 19:53 ReversedListValidator.cpp
-rw-r--r--. 1 biery zh 2752 Oct 27 19:53 ReversedListValidator.hpp

./schema:
-rwxr-xr-x. 1 biery zh  660 Oct 27 19:53 generate.sh*  <-- source
-rw-r--r--. 1 biery zh 3448 Oct 27 19:53 listrev-job.json  <-- Derived
-rw-r--r--. 1 biery zh 1331 Oct 27 19:53 listrev-job.jsonnet  <-- source
-rw-r--r--. 1 biery zh  167 Oct 27 19:53 listrev-rdlg-make.jsonnet  <-- source
-rw-r--r--. 1 biery zh  632 Oct 27 19:53 listrev-rdlg-schema.jsonnet  <-- source

./test:
-rwxr-xr-x. 1 biery zh  871 Oct 27 19:53 list_reversal_app.json*  <-- Obsolete
```

Question: from where do I get a recent version of _moo_?
* Brett's releases: [https://github.com/brettviren/moo/releases](https://github.com/brettviren/moo/releases)
* Here is what I learned from Pengfei and Alessandro:
```
### Initially ###
cd <MyTopDir>
source ./setup_build_environment
setup python  # 'current' is v3.8.3b
# Create a python virtual env, e.g named as “moo_venv”
python -m venv moo_venv
# Activate the venv
source moo_venv/bin/activate
# Install all dependencies
pip install jsonnet jsonpointer Jinja2 anyconfig numpy jsonschema
# install the moo module
pip install git+git://github.com/brettviren/moo.git
# Now you will have “moo” command available
which moo

### On subsequent logins ###
cd <MyTopDir>
source ./setup_build_environment
setup python  # 'current' is v3.8.3b
source moo_venv/bin/activate
which moo
```
* A remaining question is how to pick a particular version of code from the _moo_ repo, rather than just getting the HEAD of the _master_ branch (this is just a question about how to use GitHub, I'm sure)

***

### One set of steps to reproduce _listrev_ generated files

01-Nov-2020, Here are the steps that I used to re-create the generated files in the _listrev_ repo (on the _jcfreeman2/build_against_daq-buildtools_develop_ branch)

```
mkdir <MyTopDir>
cd <MyTopDir>
curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/v1.2.1/bin/quick-start.sh
chmod +x quick-start.sh
./quick-start.sh
cd sourcecode
git clone https://github.com/DUNE-DAQ/appfwk.git
git clone https://github.com/DUNE-DAQ/cmdlib.git
cd ..
. ./setup_build_environment  # Only needs to be done once in a given shell
./build_daq_software.sh --install
cd sourcecode/
git clone https://github.com/DUNE-DAQ/listrev.git
cd listrev/
git checkout jcfreeman2/build_against_daq-buildtools_develop 
cd ../../
./build_daq_software.sh --install
setup python  # 'current' is v3.8.3b
# Create a python virtual env, e.g named as “moo_venv”
python -m venv moo_venv
# Activate the venv
source moo_venv/bin/activate
# Install all dependencies
pip install jsonnet jsonpointer Jinja2 anyconfig numpy jsonschema
# install the moo module
pip install git+git://github.com/brettviren/moo.git
git clone https://github.com/brettviren/moo.git
cd moo
git checkout 0.2.0
cd ..
cd sourcecode/listrev/schema/
### edit generate.sh to make the following changes:
--- a/schema/generate.sh
+++ b/schema/generate.sh
@@ -8,14 +8,16 @@ set -x
 render () {
     local name="$1" ; shift
     local What="$1" ; shift
-    local outdir="${1:-$srcdir/src/${name}}"
+    local outdir="${1:-$srcdir/include/listrev/${name}}"
     local what="$(echo $What | tr '[:upper:]' '[:lower:]')"
     local tmpl="o${what}.hpp.j2"
     local outhpp="$outdir/${What}.hpp"
     mkdir -p $outdir
     moo -g '/lang:ocpp.jsonnet' -M $mydir  \
+        -M "<MyTopDir>/moo/moo/jsonnet-code" \
+        -T "<MyTopDir>/moo/moo/templates" \
         -A path="dunedaq.listrev.${name}" \
-        -A ctxpath="dunedaq.listrev" \
+        -A ctxpath="dunedaq" \
         -A os="listrev-${name}-schema.jsonnet" \
            render omodel.jsonnet $tmpl \
            > $outhpp
### end of generate.sh changes
./generate.sh 
moo -M "`pwd`/../../appfwk/schema" compile listrev-job.jsonnet > listrev-job.json
# check that only generate.sh has substantive changes
git status
# see that new files were created underneath the include directory
ls -alF ../include/listrev/rdlg/
# see that a new instance of listrev-job.json was created, too
ls -alF

# Question:  if I want to change the number of integers generated in a run of the listrev job, 
# may I simply edit the value of the "nIntsPerList" parameter in listrev-job.json, or would I
# need to edit the parameter value in listrev-job.jsonnet and re-generate listrev-job.json?
# (I hope that I can directly edit values in the *.json file.)
```

03-Nov-2020, Alternative steps that take advantage of Pengfei'e 'venv' setup script:

```
mkdir <MyTopDir>
cd <MyTopDir>
curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/develop/bin/quick-start.sh
chmod +x quick-start.sh
./quick-start.sh
source ./setup_build_environment
source  setup_python_venv
cd sourcecode
git clone https://github.com/DUNE-DAQ/appfwk.git
git clone https://github.com/DUNE-DAQ/cmdlib.git
cd ..
. ./setup_build_environment  # Only needs to be done once in a given shell
./build_daq_software.sh --install
cd sourcecode/
git clone https://github.com/DUNE-DAQ/listrev.git
cd listrev/
git checkout jcfreeman2/build_against_daq-buildtools_develop 
cd ../../
./build_daq_software.sh --install
cd sourcecode/listrev/schema/
### edit generate.sh to make the following changes:
--- a/schema/generate.sh
+++ b/schema/generate.sh
@@ -8,14 +8,16 @@ set -x
 render () {
     local name="$1" ; shift
     local What="$1" ; shift
-    local outdir="${1:-$srcdir/src/${name}}"
+    local outdir="${1:-$srcdir/include/listrev/${name}}"
     local what="$(echo $What | tr '[:upper:]' '[:lower:]')"
     local tmpl="o${what}.hpp.j2"
     local outhpp="$outdir/${What}.hpp"
     mkdir -p $outdir
     moo -g '/lang:ocpp.jsonnet' -M $mydir  \
         -A path="dunedaq.listrev.${name}" \
-        -A ctxpath="dunedaq.listrev" \
+        -A ctxpath="dunedaq" \
         -A os="listrev-${name}-schema.jsonnet" \
            render omodel.jsonnet $tmpl \
            > $outhpp
### end of generate.sh changes
./generate.sh 
moo -M "`pwd`/../../appfwk/schema" compile listrev-job.jsonnet > listrev-job.json
# check that only generate.sh has substantive changes
git status
# see that new files were created underneath the include directory
ls -alF ../include/listrev/rdlg/
# see that a new instance of listrev-job.json was created, too
ls -alF

# In subsequent login shells, one needs to 
source setup_python_venv
# in order to get access to moo...
```

04-Nov-2020, KAB: Question related to command+data code & config generation:
1. How would we specify that a parameter can be defaulted (i.e. left out) in the JSON file?
1. How should nested parameters be represented in the *-make.jsonnet file?
1. Why can't we use `s.string` as a type when defining fields inside a record?
1. Is it true that there isn't really anything that ties the Struct/Nljs creation to the JSON creation?  (I don't see any reference to the *-schema.jsonnet file in the *-job.jsonnet and *-make.jsonnet files.)

Reference documentation
* moo oschema functions: [https://github.com/brettviren/moo/blob/master/moo/jsonnet-code/oschema.jsonnet](https://github.com/brettviren/moo/blob/master/moo/jsonnet-code/oschema.jsonnet)
* appfwk cmd functions: [https://github.com/DUNE-DAQ/appfwk/blob/develop/schema/appfwk-cmd-make.jsonnet](https://github.com/DUNE-DAQ/appfwk/blob/develop/schema/appfwk-cmd-make.jsonnet)

06-Nov-2020, Steps to run tests of _ddpdemo_ changes so far

```
mkdir <MyTopDir>
cd <MyTopDir>
curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/develop/bin/quick-start.sh
chmod +x quick-start.sh
./quick-start.sh
### add the following lines to the setup_build_environment script to setup the HighFive package
# 12a13
# > . /cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products_dev/setup
# 36a38,39
# > setup_returns=$setup_returns"$? "
# > setup highfive v2_2_2 -q e19:prof
source ./setup_build_environment
source  setup_python_venv
cd sourcecode
git clone https://github.com/DUNE-DAQ/appfwk.git
git clone https://github.com/DUNE-DAQ/cmdlib.git
cd ..
. ./setup_build_environment  # Only needs to be done once in a given shell
./build_daq_software.sh --install
cd sourcecode/
git clone https://github.com/DUNE-DAQ/listrev.git
cd listrev/
git checkout jcfreeman2/build_against_daq-buildtools_develop 
cd ../../
./build_daq_software.sh --install
cd sourcecode/
git clone https://github.com/DUNE-DAQ/ddpdemo.git
cd ddpdemo/
git checkout DBTandCodeGenUpdates
cd ../../
./build_daq_software.sh --install
#
. ./setup_runtime_environment
daq_application -c stdin://sourcecode/ddpdemo/schema/data-generator-job.json
# once inside the program, type "init", "conf", "start", "stop", and ^D to exit
