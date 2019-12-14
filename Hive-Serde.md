This Hive Serde will be used to represent blocks and transactions from crypto ledgers, such as the Bitcoin Blockchain, as tables in Hive. These tables can then be joined with other tables containing other relevant information, such as stock market movements or weather patterns. The following Hive Serde is available

* Bitcoin
  * BitcoinBlockSerde: Represents information about BitcoinBlock(s) containing transactions transparently as a table in Hive
* Ethereum
  * EthereumBlockSerde: Represents information about EthereumBlock(s) containing transactions transparently as a table in Hive

# Build 
Note that the [[Hadoop File Format]] and Hive Serde [are available on Maven Central](http://search.maven.org/#search%7Cga%7C1%7Chadoopcryptoledger) and you do not need to build and publish it to a local Maven anymore to use it. Furthermore, they are available from the [releases page](https://github.com/ZuInnoTe/hadoopcryptoledger/releases).

Execute 

git clone https://github.com/ZuInnoTe/hadoopcryptoledger.git hadoopcryptoledger

You can build the application by changing to the directory hadoopcryptoledger/hiveserde and using the following command:

../gradlew clean build

# Deploy
After the build you will find the Serde in ./build/libs/hadoopcryptoledger-hiveserde-1.2.1.jar
It is assumed that you have build hadoopcryptoledger-fileformat-1.2.1.jar 
Alternatively you can download both from the [release page](https://github.com/ZuInnoTe/hadoopcryptoledger/releases).

You need to put it into a local directory (e.g. /tmp/hadoopcryptoledger-hiveserde-1.2.1.jar) and execute hive. Enter the following line every time you start hive:
```
add jar /tmp/hadoopcryptoledger-fileformat-1.2.1.jar 
add jar /tmp/hadoopcryptoledger-hiveserde-1.2.1.jar 
```

Note the order in which you add them to Hive matters!

You can configure them alternatively using the [option hive.aux.jars.path](https://cwiki.apache.org/confluence/display/Hive/AdminManual+Configuration). In this way they are automatically added during startup.

# Use with Bitcoin and Altcoin 
You can create any database in Hive:
```
create database blockchains;
```
You can then create a table containing Bitcoin Blockchain data as follows:

```
use blockchains;
```

```
CREATE EXTERNAL TABLE BitcoinBlockchain ROW FORMAT SERDE 'org.zuinnote.hadoop.bitcoin.hive.serde.BitcoinBlockSerde' STORED AS INPUTFORMAT 'org.zuinnote.hadoop.bitcoin.format.mapred.BitcoinBlockFileInputFormat' OUTPUTFORMAT 'org.apache.hadoop.mapred.lib.NullOutputFormat' LOCATION '/path/to/bitcoin/blockchain/files' TBLPROPERTIES("hadoopcryptoledger.bitcoinblockinputformat.filter.magic"="F9BEB4D9");
```

The table has the following structure:

describe BitcoinBlockchain;

Output:
```
blocksize               int                     from deserializer                                                                                                                                           
magicno                 binary                  from deserializer                                                                                                                                           
version                 int                     from deserializer                                                                                                                                           
time                    int                     from deserializer                                                                                                                                           
bits                    binary                  from deserializer                                                                                                                                           
nonce                   int                     from deserializer                                                                                                                                           
transactioncounter      bigint                  from deserializer                                                                                                                                           
hashprevblock           binary                  from deserializer                                                                                                                                           
hashmerkleroot          binary                  from deserializer                                                                                                                                           
transactions            array<struct<version:int,marker:tinyint,flag:tinyint,incounter:binary,outcounter:binary,listofinputs:array<struct<prevtransactionhash:binary,previoustxoutindex:bigint,txinscriptlen
gth:binary,txinscript:binary,seqno:bigint>>,listofoutputs:array<struct<value:decimal(38,18),txoutscriptlength:binary,txoutscript:binary>>,listofscriptwitnessitem:array<struct<stackitemcounter:binary,scrip
twitnesslist:array<struct<witnessscriptlength:binary,witnessscript:binary>>>>,locktime:int>>    from deserializer                                                                                           
auxpow                  struct<version:int,coinbasetransaction:struct<version:int,marker:tinyint,flag:tinyint,incounter:binary,outcounter:binary,listofinputs:array<struct<prevtransactionhash:binary,previo
ustxoutindex:bigint,txinscriptlength:binary,txinscript:binary,seqno:bigint>>,listofoutputs:array<struct<value:decimal(38,18),txoutscriptlength:binary,txoutscript:binary>>,listofscriptwitnessitem:array<str
uct<stackitemcounter:binary,scriptwitnesslist:array<struct<witnessscriptlength:binary,witnessscript:binary>>>>,locktime:int>,parentblockheaderhash:binary,coinbasebranch:struct<numberoflinks:binary,links:a
rray<binary>,branchsidebitmask:binary>,auxblockchainbranch:struct<numberoflinks:binary,links:array<binary>,branchsidebitmask:binary>,parentblockheader:struct<version:int,previousblockhash:binary,merkleroo
t:binary,time:int,bits:binary,nonce:int>>       from deserializer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          
```

Note the structure has also AuxPow information, but it is only available in case you read the AuxPOW information, which may be mandatory for certain Altcoins to be processed correctly. AuxPOW information can be generally be ignored for the Bitcoin blockchain, but it is relevant for Altcoins, such as Namecoin, that use the merge mining feature to enable miners to mine for Bitcoins and Altcoins in parallel.

Find more examples on how to configure the InputFileFormat via TBLPROPERTIES here: https://github.com/ZuInnoTe/hadoopcryptoledger/tree/master/examples/hive-bitcoin

See here for the available options:  https://github.com/ZuInnoTe/hadoopcryptoledger/wiki/Hadoop-File-Format#configure

# Use with Ethereum and Altcoin 
You can create any database in Hive:
```
create database blockchains;
```
You can then create a table containing Ethereum Blockchain data as follows:

```
use blockchains;
```

```
CREATE EXTERNAL TABLE EthereumBlockchain ROW FORMAT SERDE 'org.zuinnote.hadoop.ethereum.hive.serde.EthereumBlockSerde' STORED AS INPUTFORMAT 'org.zuinnote.hadoop.ethereum.format.mapred.EthereumBlockFileInputFormat' OUTPUTFORMAT 'org.apache.hadoop.mapred.lib.NullOutputFormat' LOCATION '/path/to/ethereum/blockchain/files' TBLPROPERTIES("hadoopcryptoledger.ethereumblockinputformat.useDirectBuffer"="false");
```

The table has the following structure:

describe EthereumBlockchain;

Output:
```
ethereumblockheader     struct<parenthash:binary,unclehash:binary,coinbase:binary,stateroot:binary,txtrieroot:binary,receipttrieroot:binary,logsbloom:binary,difficulty:binary,timestamp:bigint,number:decim
al(38,18),numberraw:binary,gaslimit:decimal(38,18),gaslimitraw:binary,gasused:decimal(38,18),gasusedraw:binary,mixhash:binary,extradata:binary,nonce:binary>    from deserializer                           
ethereumtransactions    array<struct<nonce:binary,value:decimal(38,18),valueraw:binary,receiveaddress:binary,gasprice:decimal(38,18),gaspriceraw:binary,gaslimit:decimal(38,18),gaslimitraw:binary,data:bina
ry,sig_v:binary,sig_r:binary,sig_s:binary>>     from deserializer                                                                                                                                           
uncleheaders            array<struct<parenthash:binary,unclehash:binary,coinbase:binary,stateroot:binary,txtrieroot:binary,receipttrieroot:binary,logsbloom:binary,difficulty:binary,timestamp:bigint,number
:decimal(38,18),numberraw:binary,gaslimit:decimal(38,18),gaslimitraw:binary,gasused:decimal(38,18),gasusedraw:binary,mixhash:binary,extradata:binary,nonce:binary>>     from deserializer                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
```
Find more examples on how to configure the InputFileFormat via TBLPROPERTIES here: https://github.com/ZuInnoTe/hadoopcryptoledger/tree/master/examples/hive-ethereum

See here for the available options:  https://github.com/ZuInnoTe/hadoopcryptoledger/wiki/Hadoop-File-Format#configure


# Use
* See [main wiki page](https://github.com/ZuInnoTe/hadoopcryptoledger/wiki)


    
Hint: It is recommended to select the relevant transactions and blocks from the provided tables and do CTAS to store them in another table using a format suitable for analytics, such as ORC or Parquet.

# More Information
Understanding the structure of Bitcoin data:

Blocks: https://en.bitcoin.it/wiki/Block

Transactions: https://en.bitcoin.it/wiki/Transactions

Understanding the structure of Ethereum data: 

Ethereum Yellow Paper http://yellowpaper.io/
