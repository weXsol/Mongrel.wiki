Welcome to the eXistdb-MongoDB-extension wiki!


```xquery
xquery version "3.0";

import module namespace gridfs="http://exist-db.org/xquery/gridfs" 
              at "java:org.exist.mongodb.xquery.GridfsModule"; 
              
let $token := gridfs:connect("mongodb://miniserver.local")
return
(
  gridfs:store($token, "mydatabase", "mycollection", "filename.txt", 
               "plain/text", "this is the content"),
  
  gridfs:store($token, "mydatabase", "mycollection", "build.xml", 
               "application/xml", "/db/apps/dashboard/build.xml"),

  gridfs:store($token, "mydatabase", "mycollection", "Readme.txt", 
               "plain/text", "/db/apps/dashboard/Readme.md"),  

  gridfs:store($token, "mydatabase", "mycollection", "filename.txt", 
               (), "/db/apps/dashboard/Readme.md"),

  gridfs:store($token, "mydatabase", "mycollection", "filename.txt", 
               "text/html", xs:anyURI('http://localhost:8080/exist/')),
  
  gridfs:close($token)
)
```

```xquery
xquery version "3.0";

import module namespace gridfs="http://exist-db.org/xquery/gridfs" 
              at "java:org.exist.mongodb.xquery.GridfsModule"; 
              
let $token := gridfs:connect("mongodb://miniserver.local")
return
(
  gridfs:stream($token, "mydatabase", "mycollection", "filename.txt", true())
)
```