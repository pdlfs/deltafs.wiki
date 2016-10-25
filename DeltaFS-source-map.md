Quick guide to the contents of the DeltaFS repo

* CMakeLists.txt: top-level cmake file for deltafs
* dev/: probably remnants of Makefiles prior to CMake switch, also symlinks to dev scripts
* include/deltafs: deltafs header files
  * deltafs_api.h: POSIX file system interface
  * deltafs_config*: used to pass build system (e.g., cmake) options
* external/pdlfs-common: clone of pdlfs-common repository
  * cmake/: cmake files for finding deps
  * dev/: nifty scripts for development
  * doc/leveldb: LevelDB doc files on log and table format
    Also useful:
    - https://www.igvita.com/2012/02/06/sstable-and-log-structured-storage-leveldb/
    - https://ayende.com/blog/161442/reviewing-leveldb-part-vi-the-log-is-base-for-atomicity
  * include/pdlfs-common: LevelDB and RADOS header files
  * src/
    * ectrie: Entropy-coded trie code from SILT paper
    * leveldb: LevelDB source code
    * rados: RADOS code, including OSD, FIO interfaces
    * <files>: mostly LevelDB source code, hash algorithms
    * TODO: look at dcntl.cc, fio.cc, fstypes.cc, gigaplus.cc, index_cache.cc, lease.cc, lookup_cache.cc, margo_rpc.cc/h, mdb.cc, mercury_rpc.cc/h, osd.cc, osd_internal.cc/h, posix_fio.h, posix_sock.h, rpc.cc
* src/
  * cmds/deltafs_shell.cc: shell interface to DeltaFS (for debugging and testing?)
  * server/deltafs_server.cc: starts metadata server in a dedicated MPI thread
  * libdeltafs/
    * deltafs_api.cc: 

Useful terms:
- MDS: metadata server

