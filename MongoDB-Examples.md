> Please check [the tests](https://github.com/dizzzz/Mongrel/tree/master/java/test/src/org/exist/mongodb/test) for more complete set of runnable examples.

***

## List all databases


```xquery
xquery version "3.0";

(:
 : Example: list all databases in mongodb
 :
 : Script can be run in eXide
 : 
 : User must be either DBA or in group mongodb
 :)
import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";


let $mongoUrl   := "mongodb://miniserver.local"

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)

return
    (: return all databases :)
    mongodb:list-databases($mongodbClientId)
```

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
let $content    := '{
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
let $query      := "{name: 'MongoDB'}"

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)

return
    mongodb:find($mongodbClientId, $database, $collection, $query)
```

## Count documents

```xquery
xquery version "3.0";

(:
 : Example: Count documents in collection, optionally
 :          filter with query
 : 
 : User must be either DBA or in group mongodb
 :)

import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";

let $mongoUrl   := "mongodb://miniserver.local"
let $database   := "mydatabase"
let $collection := "mycollection"
let $query      := "{name: 'MongoDB'}"

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)

(: two functions :)
return
(
   mongodb:count-documents($mongodbClientId, $database, $collection),
   mongodb:count-documents($mongodbClientId, $database, $collection, $query)
)
```

## Execute serverside script
Features and limitations are described on [Manual](http://docs.mongodb.org/manual/reference/command/eval/) ; The example is taken from the manual as well.

``` xquery
xquery version "3.0";

(:
 : Example: Execute javascript on server with provided parameters.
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
mongodb:eval($mongodbClientId, $database, 

    (: Javascript :)
    'function(name, incAmount ) {
    
    var doc = db.myCollection.findOne( { name : name } );
    
    doc = doc || { name : name , num : 0 , total : 0 , avg : 0 };
    
    doc.num++;
    doc.total += incAmount;
    doc.avg = doc.total / doc.num;
    
    db.myCollection.save( doc );
    return doc;  }', 
    
    (: Parameters :)
    ("eliot", 5)   )
```

## Execute server command

```xquery
xquery version "3.0";

(:
 : Example: Execute command on server
 : 
 : User must be either DBA or in group mongodb
 :)


import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";

let $mongoUrl   := "mongodb://miniserver.local"
let $database   := "db"

(: connect to mongodb :)
let $mongodbClientId := mongodb:connect($mongoUrl)

return
    mongodb:command($mongodbClientId, $database, '{ buildInfo: 1 }' )
```