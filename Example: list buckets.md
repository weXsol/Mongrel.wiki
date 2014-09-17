``` xquery
xquery version "3.0";

(:
 : Example: list all buckets in mongodb
 :
 : Script can be run in eXide
 : 
 : User must be either DBA or in group mongodb
 :)

import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";

import module namespace gridfs = "http://exist-db.org/xquery/gridfs" 
                at "java:org.exist.mongodb.xquery.GridfsModule";

let $mongoUrl   := "mongodb://miniserver.local"

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)


return
    for $db in mongodb:list-databases($mongodbClientId)

    return 
      for $bucket in gridfs:list-buckets($mongodbClientId, $db)
      return
        $mongodbClientId || ":" || $db || ":" || $bucket
```