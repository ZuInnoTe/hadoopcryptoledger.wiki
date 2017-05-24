This is a Flink application written in Scala demonstrating some of the capabilities of the hadoopcryptoledger library and its [[Flink Datasource]] for [Apache Flink](https://flink.apache.org). It takes as input a set of files on HDFS containing Bitcoin Blockchain data. As output it returns the sum of all outputs of all transactions found in the data. It has successfully been tested with the Hortonworks Sandbox VM 2.5, but other Hadoop distributions should work equally well. Flink 1.2 was used for testing (note: you may need to put the file [flink-hadoop-compatibility*.jar](https://search.maven.org/#search%7Cga%7C1%7Cflink-hadoop) in the lib folder of your flink distribution).

# Getting blockchain data
You need to download and verify blockchain data using a tool. [Bitcoin Core](https://bitcoin.org/en/download) (use the most recent version!) has been used for this project. Once you have installed it then simply start it and let it download the whole blockchain (can take several hours). You need at least 70-100 GB free space (depending on the size of the blockchain more). Once you have downloaded the blockchain, you will find in your user directory in the subdirectory .bitcoin/blocks/*.dat all the bitcoin data.

You can put it on your HDFS cluster by executing the following commands:

hadoop fs -mkdir -p /user/flink/bitcoin/input

hadoop fs -put ~./.bitcoin/blocks/blk*.dat /user/flink/bitcoin/input

After it has been copied you are ready to use the example.


# Building the example
Execute 

git clone https://github.com/ZuInnoTe/hadoopcryptoledger.git hadoopcryptoledger

You can build the application by changing to the directory hadoopcryptoledger/examples/scala-flink-bitcoinblock and using the following command:

sbt +clean +assembly +it:test

This will also execute the integration tests

You will find the jar "example-hcl-flink-scala-bitcoinblock.jar" in ./target/scala-2.11


# Running the example

Make sure that the output directory is clean:

hadoop fs -rm -R /user/flink/bitcoin/output

Execute the following command (to execute it using a local master)

flink run example-hcl-spark-scala-bitcoinblock.jar --input hdfs://localhost:8020/user/flink/bitcoin/input --output hdfs://localhost:8020/user/flink/bitcoin/output

After the Flink job has completed, you find the result in /user/flink/bitcoin/output. You can display it using the following command:

hadoop fs -text /user/cloudera/bitcoin/output

# More Information

Understanding the structure of Bitcoin data:

Blocks: https://en.bitcoin.it/wiki/Block

Transactions: https://en.bitcoin.it/wiki/Transactions