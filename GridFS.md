# Introduction

A short introduction on GridFS is available on [What is GridFS](What-is-GridFS-%3F)

# Use cases

The GridFS extension can be used as following:

- As storage medium for XML documents/fragments outside eXist-db
- As external storage medium for (large) non XML documents 
 - in eXist-db nonXML documents are stored as normal files in the filesystem. Drawbacks of this medium are e.g. longer time of the backup/restore process, scalability (max. inodes on some filesystems), performance (e.g. virus scanner).

 - share (large) non XML documents with 2 or more  eXist-db instances
- As buffer/cache of results of queries (XML fragments) outside the database.
 