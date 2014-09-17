```xquery
xquery version "3.0";

(:
 : Example: retrieve document from mongodb, stream result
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

(: get retrieve data from database :)
let $data := gridfs:get-findone-by-objectid($mongodbClientId, $database, 
                                    $collection, $id, true())
return
  (: stream document to user :)
  response:stream-binary($data, "image/png", 'exide.png')
```