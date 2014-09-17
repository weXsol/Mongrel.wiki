```xquery
xquery version "3.0";

(:
 : Example: store documents in GridFs
 :
 : Script can be started from eXide
 : User must be either DBA or in group mongodb
 :)

import module namespace mongodb = "http://exist-db.org/xquery/mongodb" 
                at "java:org.exist.mongodb.xquery.MongodbModule";

import module namespace gridfs = "http://exist-db.org/xquery/gridfs" 
                at "java:org.exist.mongodb.xquery.GridfsModule";

let $mongoUrl   := "mongodb://miniserver.local"
let $database   := "mydatabase"
let $collection := "mycollection"

let $mongodbClientId := mongodb:connect($mongoUrl)
return
    (
        (: Store text fragment as document :)
        gridfs:store($mongodbClientId, $database, $collection, 
                     "filename.txt", "plain/text", 
                     "this is the content"),
                     
        (: Store XML document as XML doocument :)
        gridfs:store($mongodbClientId, $database, $collection, 
                    "build.xml", "application/xml",
                     doc("/db/apps/dashboard/build.xml")),
                     
        (: Store nonXML document as document :)
        gridfs:store($mongodbClientId, $database, $collection, 
                     "Readme.txt", "plain/text",
                     util:binary-doc("/db/apps/dashboard/Readme.md")),
                     
        (: Store URL-content as HTML file :)
        gridfs:store($mongodbClientId, $database, $collection, 
                    "filename.html", "text/html",
                     xs:anyURI('http://localhost:8080/exist/')),
                     
        (: Store nonXML document, determine mimetype automagically :)
        gridfs:store($mongodbClientId, $database, $collection, 
                     "exide.png", (),
                     util:binary-doc("/db/apps/eXide/resources/images/exide.png")),
                     
        (: Close connection :)
        mongodb:close($mongodbClientId)
    )
```