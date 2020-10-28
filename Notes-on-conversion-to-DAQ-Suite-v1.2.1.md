27-Oct-2020, KAB:  here are some notes/thoughts on converting the _ddpdemo_ package to be compatible with v1.2.1 of the DAQ Software Suite.

Some references:
* Brett's [DAQ Object Schema](https://brettviren.github.io/moo/dunedaq-appfwk-schema.html) and [Command 'repl'](https://brettviren.github.io/dune-daq-repl/ddrepl.html) pages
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

