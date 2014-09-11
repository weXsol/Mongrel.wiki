```xquery
xquery version "3.0";

import module namespace mongodb="http://exist-db.org/xquery/mongodb" 
              at "java:org.exist.mongodb.xquery.MongodbModule"; 

import module namespace gridfs="http://exist-db.org/xquery/gridfs" 
              at "java:org.exist.mongodb.xquery.GridfsModule"; 

(:  connect :)            
let $token := mongodb:connect("mongodb://miniserver.local")

(:  store document :)
let $result := gridfs:store($token, "mydatabase", "mycollection", 
                 "exide.png", (), 
                 util:binary-doc("/db/apps/eXide/resources/images/exide.png"))


(:  get object id from stored document :)
let $id := $result//id
return
  (: stream document to user :)
  response:stream-binary(
       gridfs:get-findone-by-objectid($token, "mydatabase",                                            
                       "mycollection", $id, true()), 
                "image/png", 'exide.png')
```