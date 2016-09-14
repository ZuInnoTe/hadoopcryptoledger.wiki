# Release 1.0.1
**This release is in progress and not yet released.**

* Bitcoin
 * Added Tests for UDFs
 * Added further input parameter checks to UDFs
 * Increased default maximum block size to 2 MB. Please note that this is also configurable and can be set to higher/lower values
 * Added example for Spark2
 * Added example for Spark2 SparkSQL/Dataset API
 * Added example for Spark written in Scala
 * Hive Serde: Pass tblproperties to Configuration so that the BitcoinBlockInputFormat can be configured via tblproperties (e.g. hadoopcryptoledger.bitcoinblockinputformat.filter.magic)
* ...

# Release 1.0.0

* Bitcoin
 * Initial Release of Hadoop InputFormat with different granularity (BitcoinBlock, BitcoinTransaction, BitcoinRawBlock), Hive Serde and HiveUDFs
 * Examples: hive, spark-bitcoinblock, hadoop-bitcoinblock, hadoop-transaction