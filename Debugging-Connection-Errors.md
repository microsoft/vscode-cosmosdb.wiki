# Connecting to Mongo DB via Azure Cosmos DB Emulator (Windows)

Try the following:
1) Make sure you have the Azure Cosmos DB Emulator installed (https://docs.microsoft.com/en-us/azure/cosmos-db/local-emulator)
2) Make sure the emulator has been started, with the MongoDB endpoint enabled (it is no longer enabled by default as of version 2.4.3, see https://docs.microsoft.com/en-us/azure/cosmos-db/local-emulator). For example (change path appropriately):
```
"C:\Program Files\Azure Cosmos DB Emulator\Microsoft.Azure.Cosmos.Emulator.exe" /EnableMongoDbEndpoint
```

3) Make sure the `cosmosDB.emulator.mongoPort` setting in vscode matches the port used by the emulator. By default this is 10255.

For more information, see https://docs.microsoft.com/en-us/azure/cosmos-db/local-emulator.

> Note: if you encounter an error saying the mongo shell version is not supported. You may be able to specify the version of your mongo shell in the emulator command line argument. You can refer to [CosmosDB emulator windows arguments](https://learn.microsoft.com/azure/cosmos-db/emulator-windows-arguments) to find out all the supported mongo shell versions.

# Connecting to local Mongo DB server

Make sure Mongo DB has been installed as a service or else has been started manually, for example (Windows):
```
c:\Program Files\MongoDB\Server\4.2\bin\mongod.exe
```

# Note to Page Maintainers  

This document and its URL are referenced in the Azure Databases extension and should remain available. The contents of this page should not change in a way that alters its intended purpose, as it is suggested to users encountering emulator connectivity issues.  
