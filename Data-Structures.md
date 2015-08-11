# Current directory cache
The data structure of the current directory cache `.dircache/index` is defined in [cache.h](https://github.com/vijairaj/seed-git/blob/seed-annotated/cache.h#L25)

| [Cache Header](#cache-header)         | 
|---------------------------------------|
| [Cache Entry](#cache-entry) 1         |
| [Cache Entry](#cache-entry) 2         |
| ...                                   |
| [Cache Entry](#cache-entry) 3         |

## Cache Header
    struct cache_header {
        unsigned int signature;
        unsigned int version;
        unsigned int entries;
        unsigned char sha1[20];
    };

## Cache Entry
    struct cache_entry {
        struct cache_time ctime;
        struct cache_time mtime;
        unsigned int st_dev;
        unsigned int st_ino;
        unsigned int st_mode;
        unsigned int st_uid;
        unsigned int st_gid;
        unsigned int st_size;
        unsigned char sha1[20];
        unsigned short namelen;
        unsigned char name[0];
    };

# Object database
| [Object Header](#object-header)  |
|----------------------------------|
| [Object Data](#object-data)      |

## Object Header
| Name                | Value                        |
|---------------------|------------------------------|
| **object type**     | "blob" or "tree" or "commit" |
| **space**           | " "                          |
| **object size**     | "NNNN"                       |
| **null terminator** | '\\0'                        |

## Object Data
Binary object data