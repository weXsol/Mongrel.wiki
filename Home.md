![MongoDB](https://upload.wikimedia.org/wikipedia/en/thumb/e/eb/MongoDB_Logo.png/240px-MongoDB_Logo.png) and ![eXist-db](http://exist-db.org/exist/apps/homepage/resources/img/existdb.gif)

# Introduction
The purpose of the extension is to enhance the integration possibilities of eXist-db into a corporate (NoSQL) context. MongoDB is (arguably) a most popular [non-relational](http://www.mongodb.com/blog/post/why-mongodb-popular) non-native-XML database currently in the market.

# Extension features
- [MongoDB](MongoDB) - Querying JSON
- [GridFS](GridFS) - Store / Retrieve documents with arbitrary content and sizes

# Implementation status
The current status of the extension is probably 'beta' or at least 'pre-release' or 'pre-production' (to cover myself).

### MongoDB functions
Most features are now implemented: ```store```, ```find```, but also ```eval``` & ```command``` which can be used to query data server side.

To be discussed: the need to add functions that potentially can delete data in MongoDB. In my opinion these kind of actions should be done with a different toolset. Store, Retrieve and uery should be sufficient to make a nice application.

All of the functions are documented in eXist-db but are not yet visible in eXide (bug?). The sunction signatures are self explaining and documented in this Wiki.

### GridFS
A full set of XQuery extension functions is available to manage and use documents that are stored in GridFS.
