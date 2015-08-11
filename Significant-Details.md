objects stored in the database `.dircache/objects` are self variable. That means the sha1 of the file content should yield the file name. This can be verified as follows:

    openssl sha1 < .dircache/objects/xx/yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy
---
