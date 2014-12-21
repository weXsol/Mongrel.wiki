# Some tips....

* Only the ```mongodb:connect($url)``` function requires authentication of the user. The returned ```$mongodbClientId``` can be used as a shared resource for applications in the database (note the risks of course), e.g. by storing this 'token' in the database.

* Via the URL passed to ```mongodb:connect($url)``` a large number of configuration items can be passed. For more details verify the [Java Driver API documentation](http://api.mongodb.org/java/current/com/mongodb/MongoClientURI.html)

* Install one of the two Netbeans mongo drivers ([MongoNB](http://plugins.netbeans.org/plugin/50647/mongonb), [NBMongo](http://plugins.netbeans.org/plugin/52638/nbmongo)) for easy access (browse/query) through the data.