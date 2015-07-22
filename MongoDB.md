# Introduction
A short introduction on MongoDB is available on [What is MongoDB](What-is-MongoDB%3F).

# Use cases
- Storage and retrieval of JSON documents
- Querying JSON data objects in mongodb
 - output can be directly used in Javascript modules

# XQuery functions
There are some ready to go [examples](MongoDB-Examples) available.

### Module import
```xquery
import module namespace mongodb = "http://expath.org/ns/mongo" 
                at "java:org.exist.mongodb.xquery.MongodbModule";
```

### Connect to MongoDB ([API](http://api.mongodb.org/java/current/com/mongodb/MongoClient.html#MongoClient-com.mongodb.MongoClientURI-),[URL](http://api.mongodb.org/java/current/com/mongodb/MongoClientURI.html))
```xquery
mongodb:connect($url as xs:string) as xs:string
```

### Close Mongodb connection ([API](http://api.mongodb.org/java/current/com/mongodb/Mongo.html#close--))
```xquery
mongodb:close($mongodbClientId as xs:string)
```

### Get sequence of existing mongoclientIDs
```xquery
mongodb:list-mongodb-clientids() as xs:string*
```

### List database names ([API](http://api.mongodb.org/java/current/com/mongodb/Mongo.html#getDatabaseNames--))
```xquery
mongodb:list-databases($mongodbClientId as xs:string)
```

### List collections in database ([API](http://api.mongodb.org/java/current/com/mongodb/DB.html#getCollectionNames--))
```xquery
mongodb:list-collections($mongodbClientId as xs:string, 
                         $database as xs:string)
```

### Insert JSON document ([API](http://api.mongodb.org/java/current/com/mongodb/DBCollection.html#insert-com.mongodb.DBObject...-))
```xquery
mongodb:insert($mongodbClientId as xs:string, $database as xs:string, 
               $collection as xs:string, 
               $content as xs:string*) as xs:string
```

### Query JSON documents ([API](http://api.mongodb.org/java/current/com/mongodb/DBCollection.html#find-com.mongodb.DBObject-))
```xquery
mongodb:find($mongodbClientId as xs:string, $database as xs:string, 
             $collection as xs:string, $query as xs:string) as xs:string
```

### Count documents ([API](http://api.mongodb.org/java/current/com/mongodb/DBCollection.html#count--))
```xquery
mongodb:count($mongodbClientId as xs:string, 
               $database as xs:string, 
               $collection as xs:string) as xs:int
```

```xquery
mongodb:count($mongodbClientId as xs:string, 
              $database as xs:string, 
              $collection as xs:string, 
              $query as xs:string) as xs:int
```

### Run serverside javascript ([API](http://api.mongodb.org/java/current/com/mongodb/DB.html#eval-java.lang.String-java.lang.Object...-))
See [Manual](http://docs.mongodb.org/manual/reference/command/eval/) and [tests](/dizzzz/Mongrel/blob/master/java/test/src/org/exist/mongodb/test/eval.xql).
```xquery
mongodb:eval($mongodbClientId as xs:string, $database as xs:string, 
             $query as xs:string, $params as item()* ) as xs:string
```

### Execute server command ([API](http://api.mongodb.org/java/current/com/mongodb/DB.html#command-com.mongodb.DBObject-))
See [Manual](http://docs.mongodb.org/manual/reference/command/)
```xquery
mongodb:command($mongodbClientId as xs:string, $database as xs:string, 
                $command as xs:string) as xs:string
```

### Drop collection ([API](http://api.mongodb.org/java/current/com/mongodb/DBCollection.html#drop--))
```xquery
mongodb:drop($mongodbClientId as xs:string, $database as xs:string, 
             $collection as xs:string) as xs:string
```

### Aggregate ([API](http://api.mongodb.org/java/current/com/mongodb/DBCollection.html#aggregate-java.util.List-) )
See [manual](http://docs.mongodb.org/manual/core/aggregation-pipeline/) and [tests](/dizzzz/Mongrel/blob/master/java/test/src/org/exist/mongodb/test/aggregate.xql).
```xquery
mongodb:aggregate($mongodbClientId as xs:string, $database as xs:string, 
                  $collection as xs:string,  $pipelineas xs:string*) 
                  as xs:string+
```

### Map-reduce ([API](https://api.mongodb.org/java/2.13/com/mongodb/DBCollection.html#mapReduce-java.lang.String-java.lang.String-java.lang.String-com.mongodb.MapReduceCommand.OutputType-com.mongodb.DBObject-com.mongodb.ReadPreference-))
See [manual](http://docs.mongodb.org/manual/core/map-reduce/) and [tests](/dizzzz/Mongrel/blob/master/java/test/src/org/exist/mongodb/test/map-reduce.xql).
```xquery
mongodb:map-reduce($mongodbClientId as xs:string, $database as xs:string, 
                   $collection as xs:string,  $map as xs:string
                   $reduce as xs:string, $output-target as xs:string, 
                   $output-type as xs:string, $query as xs:string ) as xs:string+
```

### Implemented but not yet documented
```xquery
mongodb:save()
mongodb:update()
mongodb:group()
```