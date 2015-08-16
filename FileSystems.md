**FileSystems** provides abstraction of file system. Whole module is based on [[Models.Features]], so contracts are separated into small features and implementations can implement only supported one. All features are places in namespace `Neptuo.FileSystems.Features`. There are features for

* Enumerating and searching for directories and files.
* Creating, reading and modifying files and directories.

Wrapper around `System.IO` file system is placed in project `Neptuo.FileSystems.Local`.