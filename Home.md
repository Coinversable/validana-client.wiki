The Validana Client is responsible for communication with the Validana Server, which it does through websockets. It can add new transactions, retrieve information about transactions and update listeners about the connection status and push messages. You can use the provided html files to [try it out](https://coinversable.github.io/validana-client/), but it is meant to be included in an existing user interface or used by another service.

Usage example:
```
const Validana = require("@coinversable/validana-client"); //If using npm package
const Validana = window.Validana; //If including dist/bundle.js on your webpage.
const client = Validana.Client.get();
//Connect to server.
client.init("myPrefix","wss://myserver.com/api/v1/");
//Send a request to the server. (Make sure to try catch in case request fails.)
const response = await client.query("myRequest", { requestData: 123 });
//Call a smart contract. (Make sure to try catch in case request fails.)
const transaction = await client.processTx(Validana.PrivateKey.generate(), "myContract", { transactionData: 123 });
if (transaction.status !== "accepted") {
    throw new Error("Transaction was rejected because: " + transaction.message);
}
```

Shortcuts:
* [Methods](Methods)
* [Design](https://www.draw.io/?chrome=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FCoinversable%2Fvalidana-client%2Fmaster%2FDesign.xml)