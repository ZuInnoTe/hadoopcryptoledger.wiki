# Release 1.2
**This release is in progress and not yet released.**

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


"hadoopcryptoledeger.bitcoinblockinputformat.issplitable" (since version 1.0.1): if true then we use the default Hadoop FileInputFormat mechanism to split files (if possible). This implies using a heuristic to find the start of a BitcoinBlock using the magic number. While this should work normally in all of the cases, it cannot be excluded that it uniquely marks the start of a Bitcoin block (e.g. in case it is part of a hash). Defaults to "false". In case of "false" it is recommended to create multiple files of at least the size of one or multiple HDFS blocks containing Bitcoin Blockchain data.
# Release 1.0.0

* Bitcoin
 * Initial Release of Hadoop InputFormat with different granularity (BitcoinBlock, BitcoinTransaction, BitcoinRawBlock), Hive Serde and HiveUDFs
 * Examples: hive, spark-bitcoinblock, hadoop-bitcoinblock, hadoop-transaction