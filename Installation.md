# The module

The extension is provided as a XAR file which can deployed as as any regular XAR file. Please check the eXist-db documentation for details.

# MongoDB

Installing MongoDB is rather easy to do:

* Download the database for your operating system from http://www.mongodb.org/downloads 
* Follow the instruction on http://docs.mongodb.org/manual/installation/ 

My recommended way of installing the MongoDB is to download a zip/tgz file and uncompress the content on a good location.

## MacOSX

For MacOSX I'd recommend to launch the database at startup by registering the database in  ```/Library/LaunchDaemons```

The following ```plist``` file can be used as reference (requires a new mongodb user):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>Label</key>
        <string>mongodb</string>
        <key>ProgramArguments</key>
        <array>
            <string>/opt/mongodb-osx-x86_64-2.6.0/bin/mongod</string>
            <string>--dbpath</string>
            <string>/opt/mongodb-osx-x86_64-2.6.0/data</string>
            <string>--logpath</string>
            <string>/opt/mongodb-osx-x86_64-2.6.0/log/mongodb.log</string>
        </array>
        <key>RunAtLoad</key>
        <true/>
        <key>KeepAlive</key>
        <true/>
        <key>UserName</key>
        <string>mongodb</string>
    </dict>
</plist>
```