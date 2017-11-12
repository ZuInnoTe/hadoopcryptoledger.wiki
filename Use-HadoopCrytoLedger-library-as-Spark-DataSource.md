This is a Spark application written in Scala demonstrating some of the capabilities of the hadoopcryptoledger library and its [plugin](https://github.com/ZuInnoTe/spark-hadoopcryptoledger-ds) for the Spark [Datasource API](http://spark.apache.org/docs/latest/sql-programming-guide.html#data-sources). It takes as input a set of files on HDFS containing Bitcoin Blockchain data. As output it returns the sum of all outputs of all transactions found in the data. It has successfully been tested with the Cloudera Quickstart VM 5.5, but other Hadoop distributions should work equally well. Spark 1.5 was used for testing.

# Getting blockchain data
See here how to fetch [[Bitcoin blockchain data|Fetching Bitcoin Core Blockchain data]].

After it has been copied you are ready to use the example.

# Building the example
Execute 

git clone https://github.com/ZuInnoTe/hadoopcryptoledger.git hadoopcryptoledger

You can build the application by changing to the directory hadoopcryptoledger/examples/scala-spark-datasource-bitcoinblock and using the following command:

sbt clean assembly test it:test

This will also execute the integration tests

You will find the jar "example-hcl-spark-scala-ds-bitcoinblock.jar" in ./target/scala-2.10

# Running the example

Make sure that the output directory is clean:

hadoop fs -rm -R /user/bitcoin/output

Execute the following command (to execute it using a local master)

spark-submit --class org.zuinnote.spark.bitcoin.example.SparkScalaBitcoinBlockDataSource --master local[8] ./target/scala-2.10/example-hcl-spark-scala-ds-bitcoinblock.jar /user/bitcoin/input /user/bitcoin/output

After the Spark job has completed, you find the result in /user/bitcoin/output. You can display it using the following command:

hadoop fs -cat /user/bitcoin/output/part-00000

# More Information

Understanding the structure of Bitcoin data:

Blocks: https://en.bitcoin.it/wiki/Block

Transactions: https://en.bitcoin.it/wiki/Transactions