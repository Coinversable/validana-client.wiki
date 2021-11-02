Methods of Client:
* **static get**(new?: boolean): Client: Make sure that the client is statically accessible as singleton. If you use new=true than rather than using the global client a new one is created, making it possible to connect to multiple Validana Servers.
* async **init**(signPrefix: string, serviceURL: string, reconnectTimeout?: number, maxReconnectTimeout?: number): void: Once called it will be able to connect to the Validana Server. The promise resolves when a connection is established, which automatically retries until it succeeds.
  * signPrefix:  Used for signing messages, to ensure the same message is never valid on two running instances of Validana. Choose something unique and use the same in the Processor and Node.
  * serviceUrl: The WEBSOCKET url it should connect to for reading. As you should only trust yourself you should use your own node here, but you can use the processor while testing. (e.g. "wss://mynode.com:8080/api/v1/")
  * reconnectTimeout: (optional) How long it should wait before trying to reconnect after losing connection. (milliseconds)
  * maxReconnectTimeout: (optional) It will slowly increase the timeout before trying to reconnect up to this number, to prevent straining the server. (milliseconds)
* connectionStatus(): number: Returns whether the client is currently connected. 0 means it is currently connected, 1+ means it is not connected for various reasons. Use Message[number] to get a string description of the reason.
* async **processTx**(privateKey: PrivateKey, contractName: string, payload: object, validTill?: number, quickFail?: boolean): TxResponseOrPush: Checks if there is a smart contract with contractName on this blockchain, if so doing a transaction for this smart contract with the given payload and validTill, signed by privateKey. Basically combines query("contracts"), signAndSend() and getProcessedTx() while hiding implementation details.
  * privateKey: the private key of the one using the contract.
  * contractName: The name of the contract you want to do a transaction for.
  * payload: the parameters with which to call the contract.
  * validTill: Till what time (milliseconds since unix epoch) the transaction is valid. 0=forever. Defaults to 15 minutes. Once a block with a processed time greater than this is created it is no longer valid, but as creating a block takes some time the block it is in may be processed just after the validTill. You can use query("time") to get the time of the latest processed block.
  * quickFail: Should it fail right away when there is no connection or wait till there is a connection instead. Defaults to false.
* async **signAndSend**(privateKey: PrivateKey, transactionId: Buffer, contractHash: Buffer, payload: object, validTill?: number, quickFail?: boolean): void: Sign a transaction and send it to be processed.
  * privateKey: The private key used for signing.
  * transactionId: The id of the transaction (16 bytes, the 'Crypto' tool can be used to generate an id.)
  * contractHash: The hash of the contract to be used
  * payload: The payload for the contract to use.
  * Till what time (milliseconds since unix epoch) the transaction is valid. 0=forever. Defaults to 15 minutes. Once a block with a processed time greater than this is created it is no longer valid, but as creating a block takes some time the block it is in may be processed just after the validTill. You can use query("time") to get the time of the latest processed block.
  * quickFail: Should it fail right away when there is no connection or wait till there is a connection instead. Defaults to false.
* async **getProcessedTx**(transactionId: Buffer): TxReponseOrPush: Wait till a transaction is processed before returning it.
  * transactionId: The id of the transaction you want to get.
* async **query**(type: string, data?: any, quickFail?: boolean): any: Send a request to the server to retrieve information.
  * type: The type of request (See [Basic queries](https://github.com/Coinversable/validana-server/wiki/Basic_queries), though you can also create your own of course.)
  * data: The request data
  * quickFail: Should it fail right away when there is no connection or wait till there is a connection instead. Defaults to false.
* **on**(event: string, listener: (data: any) => void): void: Subscribe for notifications of type 'event'. By default the type "connection" is available for changes in connection to the Validana Server. In addition any push messages from the Validana Server send with sendPush(..., event, data) can be subscribed to in this way.

Methods/variables of PublicKey:
* static isValidPublic(buffer): boolean
* static isValidAddress(string | buffer): boolean
* static addressAsBuffer(string): buffer
* static addressAsString(buffer): string
* static constructor(buffer)
* publicKey: buffer: The public key in buffer format.
* **getAddress**(): string: Get a human usable address belonging to this public/private key.
* getAddressAsBuffer(): buffer
* verify(data: buffer, signature: buffer): Verify if a message was signed with this public key.

Methods of PrivateKey:
* All methods of public key.
* static **generate**(): PrivateKey: Generate a new random private key.
* static generateNonRandom(data: Buffer, salt: Buffer): PrivateKey
* static **fromWIF**(string): PrivateKey: Reconstruct a private key from a human usable format.
* static isValidWIF(): boolean
* **toWIF**(): string: Get a human usable formatted private key.
* **sign**(buffer): buffer: Sign a piece of data, returning the signature.

Methods of Crypto (all are static).
* sha1(buffer | string): buffer
* sha256(buffer | string): buffer
* sha512(buffer | string): buffer
* ripemd160(buffer | string): buffer
* md5(buffer | string): buffer
* hash256(buffer | string): buffer: shortcut for sha256(sha256())
* hash160(buffer | string): buffer: shortcut for ripemd160(sha256())
* is{Hex,Base58,Base64,Base64Url}(string): boolean;
* {utf8,hex,base58,base64,base64Url}ToBinary(string): buffer
* binaryTo{Utf8,Hex,Base58,Base64,Base64Url}(buffer): string
* {uInt8,uInt16,uInt32,uLong}ToBinary(number): buffer
* binaryTo{UInt8,UInt16,UInt32,ULong}(buffer): number
* id(): buffer: 16 bytes of random data

Methods of Log (all are static):
* Level: defaults to Log.Warning: Do not log messages below said level.
* options.tags: If logging to Sentry set extra tags by adding them to this object.
* setReportErrors(dns, ignoreLocalHost): If using Sentry call this with the sentry dns to log errors to Sentry.
* setUser(string): If using Sentry set the user that is currently using your application.
* setRelease(string): If using Sentry use this to set the release of your application.
* debug(string, Error?): void
* info(string, Error?): void
* warn(string, Error?): void
* error(string, Error?): void
* fatal(string, Error?): void