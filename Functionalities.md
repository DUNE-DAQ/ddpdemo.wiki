This page describes the functionalities provided by the package. 
In other words, this is a description of the DAQ Modules implemented in this package and of the utilities developed for their purpose. 

# Utilities / Plugin
The package defines the interfaces for `DataStore`s whose data retrieving process is driven by keys.
The system provides support for the keys as well. 
Two concrete implementations are available: HDF5 and a "black hole".

![Interfaces](https://user-images.githubusercontent.com/31312964/97871248-1c819700-1d0c-11eb-8efc-9b24d81ce054.png)

The external dependency of HighFive::File is encapsulated in a specific implementation of `DataStore`. 
The mapping between our `StorageKey` and HDF5 paths is done with a dedicated utility to that keeps track of the version in order to apply the correct mapping. 


# Modules
* **DataGenerator** Upon receiving a *start* command, it generates chunks of memory of configurable size and puts them into a file. I repeats this operation until *stop* command is given.

* **DataTransferModule** Upon receiving a *start* command, it reads every entry from a *inputDataStore_* and copies the entry into an *outputDataStore_*. After that it sleeps until the *stop* command is given.

* **GetAllKeysTest**  Upon receiving a *start* command, it reads from a *dataStore_* the vector of *StorageKey*s contained in the store (file). After that it sleeps until the *stop* command is given.

* **SimpleDiskWriter** Once the command *start* is given, it starts writing in the configured *dataWriter_* vectors of `int`.

* **SimpleDiskReader** Upon receiving a *start* command, it reads from a *dataReader_* a single data block identified by `key_eventID_, key_detectorID_, key_geoLocationID_`. After that it sleeps until the *stop* command is given.



# Tests