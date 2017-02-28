# Release 1.2
**This release is in progress and not yet released.**


# Release 1.0.4
See [issue 6](https://github.com/ZuInnoTe/hadoopcryptoledger/issues/6)
* This is a quality assurance release
 * Added various unit tests, integration tests
 * Fixed issues reported by static analysis tools

# Release 1.0.3
* Bitcoin
  * Support for original mapred and new mapreduce API. Note this changes the package structure, see examples.

# Release 1.0.2
* Bitcoin
 * Added a new input format to work with transaction elements (input and outputs) - contribution by Márton Elek ([https://github.com/elek](https://github.com/elek))
 * Added a Spark Datasource ([spark-hadoopcryptoledger-ds](https://github.com/ZuInnoTe/spark-hadoopcryptoledger-ds)) available on https://spark-packages.org/
 * Some improvements based on static code analysis
 * Added static code analyzer to project (based on Sonarqube.com) - see results [here](https://github.com/ZuInnoTe/hadoopcryptoledger/wiki) 

# Release 1.0.1

* Bitcoin
 * Added Tests for UDFs
 * Added further input parameter checks to UDFs
 * Increased default maximum block size to 2 MB. Please note that this is also configurable and can be set to higher/lower values
 * Added example for Spark2
 * Added example for Spark2 SparkSQL/Dataset API
 * Added example for Spark written in Scala
 * Added example for Bitcoin Transaction Graph analytics written in Spark GraphX and Scala
 * the method Bitcoin.getTransactionHash does not return the reverseByteArray of the hash to make it directly comparable with getPrevTransactionHash of a BitcoinTransaction Input. In order to search for it in popular Bitcoin Explorers you simply apply the function BitcoinUtil.reverseByteArray to it and you can search for the transaction.
 * Hive Serde: Pass tblproperties to Configuration so that the BitcoinBlockInputFormat can be configured via tblproperties (e.g. hadoopcryptoledger.bitcoinblockinputformat.filter.magic etc.)
 * InputFormat: Option "hadoopcryptoledeger.bitcoinblockinputformat.issplitable" (Default: false) to make blockchain files splitable based on a heuristic. Generally it is not recommended to set it to true, but use the Bitcoin Core client to generate files containing Bitcoin Blockchain data of the size of a HDFS block.

# Release 1.0.0

* Bitcoin
 * Initial Release of Hadoop InputFormat with different granularity (BitcoinBlock, BitcoinTransaction, BitcoinRawBlock), Hive Serde and HiveUDFs
 * Examples: hive, spark-bitcoinblock, hadoop-bitcoinblock, hadoop-transaction