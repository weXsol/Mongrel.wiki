```xquery
xquery version "3.0";

import module namespace mongodb="http://exist-db.org/xquery/mongodb" 
              at "java:org.exist.mongodb.xquery.MongodbModule"; 

import module namespace gridfs="http://exist-db.org/xquery/gridfs" 
              at "java:org.exist.mongodb.xquery.GridfsModule"; 
 
(:  connect :)            
let $mongodbClientId := mongodb:connect("mongodb://miniserver.local")

return
    mongodb:list-databases($mongodbClientId)
```