Welcome to the eXistdb-MongoDB-extension wiki!

```xquery
xquery version "3.0";

import module namespace gridfs="http://exist-db.org/xquery/gridfs" 
              at "java:org.exist.mongodb.xquery.GridfsModule"; 
              
let $token := gridfs:connect("mongodb://miniserver.local")
return
(
  gridfs:store($token, "mydatabase", "mycollection", "filename.txt", "plain/text", "this is the content"),
  gridfs:close($token), 
  gridfs:close($token)
)
```