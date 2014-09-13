``` xquery
xquery version "3.0";

(: 
 : Example: store retrieve document in GridFs
 : 
 : Script must be called via REST interface
 : User must be either DBA or in group mongodb 
 :)

import module namespace mongodb="http://exist-db.org/xquery/mongodb" 
              at "java:org.exist.mongodb.xquery.MongodbModule"; 

import module namespace gridfs="http://exist-db.org/xquery/gridfs" 
              at "java:org.exist.mongodb.xquery.GridfsModule"; 

(:  connect :)            
let $mongodbClientId := mongodb:connect("mongodb://miniserver.local")

(:  store document :)
let $result := gridfs:store($mongodbClientId, "mydatabase", "mycollection", 
                 "exide.png", (), 
                 util:binary-doc("/db/apps/eXide/resources/images/exide.png"))

(:  get object id from stored document :)
let $id := $result//id
return
  (: stream document to user :)
  gridfs:stream-findone-by-objectid($mongodbClientId, "mydatabase", 
                                    "mycollection", 
                                    $id, false())

```