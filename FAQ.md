**Reuse of the client**

A GridFS operation could be done my opening a connection, execute a function with the  $mongodbClientId and close the connection. The [MongoDB java driver](http://docs.mongodb.org/ecosystem/drivers/java-concurrency/), which is used under the hood, is efficient with reusing and caching database connections:

```
let $mongodbClientId := mongodb:connect($mongoUrl)
grifd:function($mongodbClientId, ...., ....)
mongodb:close($mongodbClientId)
```

The drawback is that the ```$mongoUrl``` (potententially containing username/password information) needs to be copied or re-used in each xquery script.

Fortunately the ```$mongodbClientId```, which is essentially a reference to a configured connection, can be shared across query-scripts in the database. The ```$mongodbClientId``` can be stored as a value in a document in the database. 
Since **eXist-2.2** it is possible to define scripts that can be executed automatically during eXist-db startup. CHeck ```conf.xml``` for details. 