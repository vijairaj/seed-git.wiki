### init-db
    init-db

Initializes the git object database. First the directory .dircache/objects is created and inside that the directories 00, 01, 02 ... FF are created.

### update-cache
    update-cache file1 file2 ...

Creates the file `.dircache/index` if it doesn't exist. For each file listed in the command line it first creates a blob object in the object database and then creates *sorted* sha1 entries in the `index` file. The purpose of the index file is to record the snapshot of the current state of the tracked files. To support quick detection of changes to the tracked files, it also stores the file timestamps, size, permission and inode information.

### show-diff
TODO

### cat-file
TODO

### write-tree
TODO

### commit-tree
TODO

### read-tree
TODO