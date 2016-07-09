The Hive UDF adds cryptoledger-specific functionality to facilitate working with the data in Hive. The same functionality might also be often archived with standard Hive functionality (see [here](https://github.com/ZuInnoTe/hadoopcryptoledger/blob/master/examples/hive-bitcoin/hive-bitcoin.sql) for examples using standard Hive with the Bitcoin blockchain).

Currently the Hive UDF has the following functionality:
* Bitcoin
 * hclBitcoinScriptPattern: extracts information about the destination of a transaction based on txOutScript.  (1) a standard transfer to a Bitcoin address : "bitcoinaddress_ADRESS" where ADDRESS is the Bitcoin address, (2) an (obsolete) transfer to a public key: "bitcoinpupkey_PUBKEY" where PUBKEY is the public key, (3) in case of output that cannot be spent: "unspendable", (4) in case anyone can spend: "anyone", (5) in case of transaction puzzle: "puzzle_HASH256" where HASH256 is the puzzle (6) in all other cases null (different type of Bitcoin transaction) 
 * hclBitcoinTransactionHash: calculates the hash of a BitcoinTransaction and returns it as byte array. This can be used to link the input of a transaction with the output of the originating transaction to build a transaction graph.

# Build
Note that the [[Hadoop File Format]], the [[Hive Serde]] and the Hive UDF [are available on Maven Central](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22hadoopcryptoledger-fileformat%22) and you do not need to build and publish it to a local Maven anymore to use it. Furthermore, they are available from the [releases page](https://github.com/ZuInnoTe/hadoopcryptoledger/releases).

git clone https://github.com/ZuInnoTe/hadoopcryptoledger.git hadoopcryptoledger

You can build the application by changing to the directory hadoopcryptoledger/hiveudf and using the following command:

gradle clean build

# Deploy
Before you can deploy the Hive UDF you need to deploy the [[Hive Serde]].

After the build you will find the UDF in ./build/libs/hadoopcryptoledger-hiveudf-1.0.0.jar  Alternatively you can download it from the [release page](https://github.com/ZuInnoTe/hadoopcryptoledger/releases). 

You need to put it into a local directory (e.g. /tmp/hadoopcryptoledger-hiveudf-1.0.0.jar) and execute hive. Enter the following line every time you start hive:
```
add jar /tmp/hadoopcryptoledger-hiveudf-1.0.0.jar 
```

Furthermore, you need to add the UDF in Hive either as 
* temporary functions - will be only available in the session (see SQL command here: https://github.com/ZuInnoTe/hadoopcryptoledger/blob/master/hiveudf/src/main/resources/deploy-udf-temporary.sql)
* permanent functions - will always be available (see SQL command here: https://github.com/ZuInnoTe/hadoopcryptoledger/blob/master/hiveudf/src/main/resources/deploy-udf-permanent.sql)

# Use 
* [[Use the HadoopCryptoLedger UDF to ease processing of Bitcoin specific data in Hive]]