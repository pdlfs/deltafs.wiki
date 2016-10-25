Quick guide to the contents of the DeltaFS repo

* CMakeLists.txt: top-level cmake file for deltafs
* dev/: probably remnants of Makefiles prior to CMake switch, also symlinks to dev scripts
* include/deltafs: deltafs header files
  * deltafs_api.h: POSIX file system interface
  * deltafs_config*: used to pass build system (e.g., cmake) options
* external/pdlfs-common: clone of pdlfs-common repository
  * cmake/: cmake files for finding deps
  * dev/: nifty scripts for development
  * doc/leveldb: 