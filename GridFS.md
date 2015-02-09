# Introduction
A short introduction on GridFS is available on [What is GridFS](What-is-GridFS%3F)

# Use cases
The GridFS extension can be used as following:

- As external storage medium for (large) non XML documents 
 - in eXist-db nonXML documents are stored as normal files in the filesystem. Drawbacks of using a filesystem are e.g. longer time of the backup/restore process, scalability (max. inodes on some filesystems), performance (e.g. interruption of virus scanners).
- Share (large) (non) XML documents with 2 or more  eXist-db instances ("store once")
- As storage medium for XML documents/fragments outside eXist-db
 - E.g. buffer/cache of results of queries

# XQuery functions
There are some ready to go [examples](GridFS-Examples) available.

Module import
```xquery
import module namespace gridfs = "http://exist-db.org/xquery/gridfs" 
                at "java:org.exist.mongodb.xquery.GridfsModule";
```

List all buckets in database 
```xquery
gridfs:list-buckets($mongodbClientId as xs:string, 
                    $database as xs:string) as xs:string*
```

Retrieve document from GridFS by filename ([API](http://api.mongodb.org/java/current/com/mongodb/gridfs/GridFS.html#findOne(java.lang.String)))
```xquery
gridfs:get-by-filename($mongodbClientId as xs:string, 
                       $database as xs:string, 
                       $bucket as xs:string, 
                       $filename as xs:string, 
                       $forceBinary as xs:boolean) as item()
```

```xquery
gridfs:stream-by-filename($mongodbClientId as xs:string, 
                          $database as xs:string, 
                          $bucket as xs:string, 
                          $filename as xs:string, 
                          $as-attachment as xs:boolean) as empty()
```

Retrieve document from GridFS by objectid ([API](http://api.mongodb.org/java/current/com/mongodb/gridfs/GridFS.html#findOne(org.bson.types.ObjectId)))
```xquery
gridfs:get-by-objectid($mongodbClientId as xs:string, 
                       $database as xs:string, 
                       $bucket as xs:string, 
                       $objectid as xs:string, 
                       $forceBinary as xs:boolean) as item()
```

```xquery
gridfs:stream-by-objectid($mongodbClientId as xs:string, 
                          $database as xs:string, 
                          $bucket as xs:string, 
                          $objectid as xs:string, 
                          $as-attachment as xs:boolean) as empty()
````

Store document ([API](http://api.mongodb.org/java/current/com/mongodb/gridfs/GridFS.html#createFile(java.io.InputStream, java.lang.String)))
```xquery
gridfs:store($mongodbClientId as xs:string, 
             $database as xs:string, 
             $bucket as xs:string, 
             $filename as xs:string,
             $contentType as xs:string, 
             $content as item()) as xs:string
```

Get document properties and metadata as XML fragment
```xquery
gridfs:properties-by-objectid($mongodbClientId as xs:string, 
                              $database as xs:string, 
                              $bucket as xs:string, 
                              $objectid as xs:string) as element()
```

Remove document from GridFS ([API](http://api.mongodb.org/java/current/com/mongodb/gridfs/GridFS.html#remove(com.mongodb.DBObject)))
```xquery
gridfs:remove-by-filename($mongodbClientId as xs:string, 
                          $database as xs:string, 
                          $bucket as xs:string, 
                          $filename as xs:string) as xs:string()
```

```xquery
gridfs:remove-by-objectid($mongodbClientId as xs:string, 
                          $database as xs:string, 
                          $bucket as xs:string, 
                          $objectid as xs:string) as xs:string()
```

