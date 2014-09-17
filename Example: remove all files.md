``` xquery
xquery version "3.0";

(:
 : Example: remove all documents from GridFS
 :
 : Script can be started from eXide
 : User must be either DBA or in group mongodb
 :)

import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";

import module namespace gridfs = "http://exist-db.org/xquery/gridfs" 
                at "java:org.exist.mongodb.xquery.GridfsModule";

let $mongoUrl   := "mongodb://miniserver.local"
let $database   := "mydatabase"
let $collection := "mycollection"

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)

return
    (: iterate over all document ids :)
    for $objectid in gridfs:list-documents($mongodbClientId, $database, $collection)//id/text()
    
    return
       (: delete document and report id :)
       ( gridfs:remove-by-objectid($mongodbClientId, $database, $collection, $objectid), $objectid )
```