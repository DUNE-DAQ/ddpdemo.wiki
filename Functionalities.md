This page describes the functionalities provided by the package. In other words, this is a description of the DAQ Modules implemented in this package and of the utilities developed for their purpose. 

# Utilities / Plugin
The package defines the interfaces for `DataStore`s whose data retrieving process is driven by keys.
The system provides support for the keys as well. 
Two concrete implementations are available: HDF5 and a "black hole".

![Interfaces](https://user-images.githubusercontent.com/31312964/97737088-74ce5400-1ad4-11eb-9c1c-aaf081ad16b6.png)

# Modules
* **DataGenerator** Upon receiving a *start* command, it generates chunks of memory of configurable size and puts them into a file. I repeats this operation until *stop* command is given.

* **DataTransferModule** Upon receiving a *start* command, it reads every entry from a *inputDataStore_* and copies the entry into an *outputDataStore_*. After that it sleeps until the *stop* command is given.

* **GetAllKeysTest**  Upon receiving a *start* command, it reads from a *dataStore_* the vector of *StorageKey*s contained in the store (file). After that it sleeps until the *stop* command is given.

* **SimpleDiskWriter** Once the command *start* is given, it starts writing in the configured *dataWriter_* vectors of `int`.

* **SimpleDiskReader** Upon receiving a *start* command, it reads from a *dataReader_* a single data block identified by `key_eventID_, key_detectorID_, key_geoLocationID_`. After that it sleeps until the *stop* command is given.



# Tests