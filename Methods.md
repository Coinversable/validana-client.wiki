* **static get**(): Client: Make sure that the client is statically accessible as singleton.
* **init**(signPrefix: string, serviceURL: string, processURL?: string, signMethod?: string, reconnectTimeout?: number, maxReconnectTimeout?: number): void: Once called it will be able to connect to the Validana Server.
  * signPrefix:  Used for signing messages, to ensure the same message is never valid on two running instances of Validana. Choose something unique and use the same in the Processor and Node.
  * serviceUrl: The WEBSOCKET url it should connect to for reading. As you should only trust yourself you should use your own node here, but you can use the processor while testing. (e.g. "wss://mynode.com:8080/api/v1/")
  * processURL: (optional) The HTTP url it should connect to for posting transactions (e.g. "https://<i></i>theprocessor.com:8081/api/v1/"). If not given it will use the serviceUrl instead, though that will fail if it is connected to a node, instead of the processor.
  * signMethod: (optional) Method used for signing messages. Currently only "hash256-ecdsa-compact" is supported, which is also the default value and what is used by the Processor and Nodes.
  * reconnectTimeout: (optional) How long it should wait before trying to reconnect after losing connection. (milliseconds)
  * maxReconnectTimeout: (optional) It will slowly increase the timeout before trying to reconnect up to this number, to prevent straining the server. (milliseconds)
* isConnected(): number: Returns whether the client is currently connected to the serviceUrl. 0 means it is currently connected, 1+ means it is not connected for various reasons.
* async **processTx**(privateKey: PrivateKey, contractName: string, payload: object, validTill?: number): TxResponseOrPush: Checks if there is a smart contract with contractName on this blockchain, if so doing a transaction for this smart contract with the given payload and validTill, signed by privateKey. Basically combines query("contracts"), signAndSend() and getProcessedTx() while hiding implementation details.
  * privateKey: the private key of the one using the contract.
  * contractName: The name of the contract you want to do a transaction for.
  * payload: the parameters with which to call the contract.
  * validTill: Till what time (milliseconds since unix epoch) the transaction is valid. 0=forever, which is also the default value. Once a block with a processed time greater than this is created it is no longer valid, but as creating a block takes some time the block it is in may be processed just after the validTill. You can use query("time") to get the time of the latest processed block.
* async **signAndSend**(privateKey: PrivateKey, transactionId: Buffer, contractHash: Buffer, payload: object, validTill?: number): void: Sign a transaction and send it to be processed.
  * privateKey: The private key used for signing.
  * transactionId: The id of the transaction (16 bytes, the 'Crypto' tool can be used to generate an id.)
  * contractHash: The hash of the contract to be used
  * payload: The payload for the contract to use.
  * Till what time (milliseconds since unix epoch) the transaction is valid. 0=forever, which is also the default value. Once a block with a processed time greater than this is created it is no longer valid, but as creating a block takes some time the block it is in may be processed just after the validTill. You can use query("time") to get the time of the latest processed block.
* async **getProcessedTx**(transactionId: Buffer): TxReponseOrPush: Wait till a transaction is processed before returning it.
  * transactionId: The id of the transaction you want to get.
* async **query**(type: string, data?: any, quickFail?: boolean): any: Send a request to the server to retrieve information.
  * type: The type of request (See [Basic queries](https://github.com/Coinversable/validana-server/wiki/Basic_queries), though you can also create your own of course.)
  * data: The request data
  * quickFail: Should it fail right away when there is no  connection or wait till there is a connection instead.
* **addObserver**(observer: Observer): void: Register to be notified about the connection status and any push messages.
  * observer: The observer. Required that the class has the method update(o: Observable, arg: number | PushMessage), which will be called with the Client object and the connection status or push message). You can use 'arg typeof "number"' to determine what type of update it is: connection status change or a push message.
* hasObserver(observer: Observer): boolean: Check if observer is already registered.
* deleteObserver(observer: Observer): void: Remove an observer.