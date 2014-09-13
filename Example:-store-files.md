```xquery
xquery version "3.0";

(: 
 : Example: store documents in GridFs
 : 
 : Script can be started from eXide
 : User must be either DBA or in group mongodb 
 :)

import module namespace mongodb="http://exist-db.org/xquery/mongodb" 
              at "java:org.exist.mongodb.xquery.MongodbModule"; 

import module namespace gridfs="http://exist-db.org/xquery/gridfs" 
              at "java:org.exist.mongodb.xquery.GridfsModule"; 

let $mongodbClientId := mongodb:connect("mongodb://miniserver.local")
return
(
  gridfs:store($mongodbClientId, "mydatabase", "mycollection", "filename.txt", 
               "plain/text", "this is the content"),

  gridfs:store($mongodbClientId, "mydatabase", "mycollection", "build.xml", 
               "application/xml", doc("/db/apps/dashboard/build.xml")),

  gridfs:store($mongodbClientId, "mydatabase", "mycollection", "Readme.txt", 
               "plain/text", util:binary-doc("/db/apps/dashboard/Readme.md")),  

  gridfs:store($mongodbClientId, "mydatabase", "mycollection", "filename.txt", 
               (), util:binary-doc("/db/apps/dashboard/Readme.md")),

  gridfs:store($mongodbClientId, "mydatabase", "mycollection", "filename.txt", 
               "text/html", xs:anyURI('http://localhost:8080/exist/')),

  gridfs:store($mongodbClientId, "mydatabase", "mycollection", "exide.png", 
               (), util:binary-doc("/db/apps/eXide/resources/images/exide.png")),            

  mongodb:close($mongodbClientId)
)
```