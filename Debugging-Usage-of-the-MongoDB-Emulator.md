# Unable to reach emulator. Please ensure it is started properly.

If you get this message, try the following:
1) Make sure you have the Azure Cosmos DB Emulator installed (https://docs.microsoft.com/en-us/azure/cosmos-db/local-emulator)
2) Make sure the emulator has been started, with the MongoDB endpoint enabled (it is no longer enabled by default as of version 2.4.3, see https://docs.microsoft.com/en-us/azure/cosmos-db/local-emulator). For example (change path appropriately):
```
"C:\Program Files\Azure Cosmos DB Emulator\Microsoft.Azure.Cosmos.Emulator.exe" /EnableMongoDbEndpoint
```
3) Make sure the `cosmosDB.emulator.mongoPort` setting in vscode matches the port used by the emulator. By default this is 10255.

For more information, see https://docs.microsoft.com/en-us/azure/cosmos-db/local-emulator.