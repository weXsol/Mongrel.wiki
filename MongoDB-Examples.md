## List collections

```xquery
xquery version "3.0";

(:
 : Example: show all collections in mongodb
 : 
 : User must be either DBA or in group mongodb
 :)

import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";

let $mongoUrl   := "mongodb://miniserver.local"
let $database   := "mydatabase"

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)

return
    mongodb:list-collections($mongodbClientId, $database)
```

## Store content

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

## Query database

```xquery
xquery version "3.0";

(:
 : Example: Query mongodb
 : 
 : User must be either DBA or in group mongodb
 :)

import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";

let $mongoUrl   := "mongodb://miniserver.local"
let $database   := "mydatabase"
let $collection := "mycollection"
let $query := "{name: 'MongoDB'}"

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)

return
    mongodb:query($mongodbClientId, $database, $collection, $query)
```

## Count documents

```xquery
xquery version "3.0";

(:
 : Example: Count documents in collection
 : 
 : User must be either DBA or in group mongodb
 :)

import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";

let $mongoUrl   := "mongodb://miniserver.local"
let $database   := "mydatabase"
let $collection := "mycollection"
let $query := "{name: 'MongoDB'}"

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)

return
    mongodb:count-documents($mongodbClientId, $database, $collection)
```