Welcome to the eXistdb-MongoDB-extension wiki!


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

let $token := mongodb:connect("mongodb://miniserver.local")
return
(
  gridfs:store($token, "mydatabase", "mycollection", "filename.txt", 
               "plain/text", "this is the content"),

  gridfs:store($token, "mydatabase", "mycollection", "build.xml", 
               "application/xml", doc("/db/apps/dashboard/build.xml")),

  gridfs:store($token, "mydatabase", "mycollection", "Readme.txt", 
               "plain/text", util:binary-doc("/db/apps/dashboard/Readme.md")),  

  gridfs:store($token, "mydatabase", "mycollection", "filename.txt", 
               (), util:binary-doc("/db/apps/dashboard/Readme.md")),

  gridfs:store($token, "mydatabase", "mycollection", "filename.txt", 
               "text/html", xs:anyURI('http://localhost:8080/exist/')),
               
  gridfs:store($token, "mydatabase", "mycollection", "exide.png", 
               (), util:binary-doc("/db/apps/eXide/resources/images/exide.png")),            
              
  mongodb:close($token)
)
```

```xquery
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
let $token := mongodb:connect("mongodb://miniserver.local")

(:  store document :)
let $result := gridfs:store($token, "mydatabase", "mycollection", "exide.png", 
                            (), util:binary-doc("/db/apps/eXide/resources/images/exide.png"))
                            
(:  get object id from stored document :)
let $id := $result//id
return
  (: stream document to user :)
  gridfs:stream-findone-by-objectid($token, "mydatabase", "mycollection", $id, false())
```

```xquery
xquery version "3.0";

import module namespace mongodb="http://exist-db.org/xquery/mongodb" 
              at "java:org.exist.mongodb.xquery.MongodbModule"; 

import module namespace gridfs="http://exist-db.org/xquery/gridfs" 
              at "java:org.exist.mongodb.xquery.GridfsModule"; 
 
(:  connect :)            
let $token := mongodb:connect("mongodb://miniserver.local")

return
    mongodb:list-databases($token)
```