# Some tips....

* Only the ```mongodb:connect()``` function requires authentication of the user. The returned ```$mongodbClientId``` can be used as a shared resource for applications in the database (note the risks of course), e.g. by storing this 'token' in the database.

