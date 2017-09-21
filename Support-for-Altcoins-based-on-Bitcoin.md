Bitcoin inspired numerous Altcoins that are based on the Bitcoin technology itself. The good news is that most of the Altcoins can directly be analyzed with HadoopCryptoLedger, because the data structures are the same. 

For example, by changing the MagicNumber in the Options, you can easily read Litecoin, Namecoin or Zcash data (see [here](https://github.com/ZuInnoTe/hadoopcryptoledger/wiki/Hadoop-File-Format#configure)).

Note that Bitcoin Cash is supported as well without any change. However, due to the different size of the blocks of up to 8 MB you need to configure the [option](https://github.com/ZuInnoTe/hadoopcryptoledger/wiki/Hadoop-File-Format#configure) hadoopcryptoledger.bitcoinblockinputformat.maxblocksize to 8 * 1024 * 1024.
The default maxblocksize is since version 1.0.7 8 MB to cater for the Bitcoin standard segwit2x.