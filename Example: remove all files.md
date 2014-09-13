``` xquery
xquery version "3.0";

import module namespace mongodb="http://exist-db.org/xquery/mongodb" 
              at "java:org.exist.mongodb.xquery.MongodbModule"; 

import module namespace gridfs="http://exist-db.org/xquery/gridfs" 
              at "java:org.exist.mongodb.xquery.GridfsModule"; 

let $mongodbClientId := mongodb:connect("mongodb://miniserver.local")
let $database := "mydatabase" 
let $bucket := "mycollection"

return
    for $objectid in gridfs:list-documents($mongodbClientId, $database, $bucket)//id/text()
    let $nop := gridfs:remove-by-objectid($mongodbClientId, $database, $bucket, $objectid)
    return
        $objectid
```
