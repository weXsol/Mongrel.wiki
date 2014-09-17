``` xquery
xquery version "3.0";

(:
 : Example: stream document from mongodb
 :
 : Script must be stored in database.
 : 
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

(: store document into mongodb :)
let $result := gridfs:store($mongodbClientId, $database, $collection, 
                 "exide.png", (), 
                 util:binary-doc("/db/apps/eXide/resources/images/exide.png"))

(: get object id from stored document :)
let $id := $result//id

(: stream data directly from mongodb :)
return
    gridfs:stream-findone-by-objectid($mongodbClientId, $database, 
                                      $collection, $id, true())
```