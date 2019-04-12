The proxy is a standard Windows console application. 

## Binaries
Full binaries are provided in the build artifacts from Appveyor. README.MD has a link to the latest build: just download and extract the files somewhere on your hard drive. 

## Dependencies

.NET 4.6.1.

This has only been tested on Windows Server 2016/10: other platforms have not been tested and therefore aren't supported.

**NOTE:** Mono supports .NET 4.7 (http://www.mono-project.com/docs/about-mono/compatibility/): Linux users may be in luck & feedback is welcome.

Kills are persisted in MongoDB: 3.2.9 is the minimum tested version. 

MongoDB is currently free: you can get a copy at https://www.mongodb.com/download-center#community, installation notes are at https://docs.mongodb.com/tutorials/install-mongodb-on-windows/. Alternatively, you can use a free DB from https://mlab.com/. *Mongo Atlas is currently not supported.*


## Command line options

To get command line options:

`dotnet zKbProxy.dll run -?`

To get a complete set of options please refer to the command line help.

### Examples

Run without Mongo:

`dotnet zKbProxy.dll run -nocache`


Run with a local Mongo instance:

`dotnet zKbProxy.dll run -svr 127.0.0.1`


Run with a local Mongo instance with a specific database & collection, the proxy's web service on port 8080, streaming with a max buffer size of 2000 kills

`dotnet zKbProxy.dll run -svr 127.0.0.1 -db zKbKills -col killCollection -port 8080 --liveBuffer 2000`

## Hosting
You can either run as a console application from a shell, or through Task Manager. 

Task Manager gives you easy background execution, without the hassle of installing services, IIS, etc. If you use Task Manager, set the options to:
* Enable `Start on system startup`
* Enable `Run whether the user is logged in or not`
* Disable `Stop the task if it runs longer than...`
* Set `If the task fails, retry...` options.
* Set `If the task is already running` to `Do not start a new instance`

