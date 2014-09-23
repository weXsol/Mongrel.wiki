# Introduction

A short introduction on GridFS is available on [What is GridFS](What-is-GridFS-%3F)

# Use cases

## MongoDB
- Storage and retrieval of JSON documents
- Querying JSON data objects in mongodb
 - output can be directly used in Javascript modules

## GridFS
The GridFS extension can be used as following:

- As external storage medium for (large) non XML documents 
 - in eXist-db nonXML documents are stored as normal files in the filesystem. Drawbacks of using a filesysten are e.g. longer time of the backup/restore process, scalability (max. inodes on some filesystems), performance (e.g. interruption of virus scanners).
- Share (large) (non) XML documents with 2 or more  eXist-db instances ("store once")
- As storage medium for XML documents/fragments outside eXist-db
 - E.g. buffer/cache of results of queries

 