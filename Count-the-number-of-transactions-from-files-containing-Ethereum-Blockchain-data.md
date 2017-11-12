This is a MapReduce application demonstrating some of the capabilities of the hadoopcryptoledger library. It takes as input a set of files on HDFS containing Ethereum Blockchain data. As output it returns the number of transactions found in the blockchain data. It has successfully been tested with the Cloudera Quickstart VM 5.5 and HDP Sandbox 2.5, but other Hadoop distributions should work equally well.

# Getting blockchain data
See here how to fetch [[Ethereum blockchain data|Fetching Ethereum Core Blockchain data]].

After it has been copied you are ready to use the example.

# Building the example
Execute 

git clone https://github.com/ZuInnoTe/hadoopcryptoledger.git hadoopcryptoledger

You can build the application by changing to the directory hadoopcryptoledger/examples/mapreduce-ethereumblock and using the following command:

../gradlew clean build integrationTest

This will also execute the integration tests validating readiness of the application

# Running the example

Make sure that the output directory is clean:

hadoop fs -rm -R /user/ethereum/output

Execute the following command

hadoop jar ./build/libs/example-hcl-mr-ethereumblock-0.1.0.jar org.zuinnote.hadoop.ethereum.example.driver.EthereumBlockCounterDriver /user/ethereum/input /user/ethereum/output

After the map/reduce job has completed, you find the result in /user/ethereum/output. You can display it using the following command:

hadoop fs -cat /user/ethereum/output/part-r-00000

# More Information
Understanding the structure of Ethereum data:

Ethereum Yellow paper: http://yellowpaper.io/