# What is GridFS?

From the [manual](http://docs.mongodb.org/manual/core/gridfs/):

> GridFS is a specification for storing and retrieving files that exceed the BSON-document size limit of 16MB. Instead of storing a file in a single document, GridFS divides a file into parts, or chunks, and stores each of those chunks as a separate document.

From [Wikipedia](http://en.wikipedia.org/wiki/MongoDB)

> MongoDB can be used as a file system, taking advantage of load balancing and data replication features over multiple machines for storing files.
> This function, called GridFS, is included with MongoDB drivers and available with no difficulty for development languages. MongoDB exposes functions for file manipulation and content to developers. GridFS is used, for example, in plugins for NGINX and lighttpd. Instead of storing a file in a single document, GridFS divides a file into parts, or chunks, and stores each of those chunks as a separate document.
> In a multi-machine MongoDB system, files can be distributed and copied multiple times between machines transparently, thus effectively creating a load-balanced and fault-tolerant system.

Summarising: for a user, GridFS is a specification to store files with a simple API. MongodDB provides an implementation for this specification.


References
- [GridFS reference](http://docs.mongodb.org/manual/reference/gridfs/)
- [Grid FS](http://www.slideshare.net/chrisjpowers/grid-fs) - by Chris Powers
- [When to use GridFS?](http://blog.mongodirector.com/when-to-use-gridfs/) - MongoDirector