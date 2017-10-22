You need to download and verify blockchain data using a tool. [Litecoin](https://litecoin.org/) (use the most recent version!) has been used for this project. Once you have installed it then simply start it and let it download the whole blockchain (can take several hours). You need at least 10 GB free space (depending on the size of the blockchain more). Once you have downloaded the blockchain, you will find in your user directory in the subdirectory litecoin/blocks/blk*.dat all the bitcoin data.

Note do NOT copy the rev*.data data from this folder. It is not relevant for analysis purposes.

You can put it on your HDFS cluster by executing the following commands:

hadoop fs -mkdir -p /user/spark/litecoin/input

hadoop fs -put ~./litecoin/blocks/blk*.dat /user/spark/litecoin/input

After it has been copied you are ready to use the example.