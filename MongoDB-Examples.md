# Store content

```xquery
xquery version "3.0";

(:
 : Example: store data into mongodb
 : 
 : User must be either DBA or in group mongodb
 :)

import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";

let $mongoUrl   := "mongodb://miniserver.local"
let $database   := "mydatabase"
let $collection := "mycollection"
let $content := '{
   "name" : "MongoDB",
   "type" : "database",
   "count" : 1,
   "info" : {
               x : 203,
               y : 102
             }
}'

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)

return
    mongodb:insert($mongodbClientId, $database, $collection, $content)
```
