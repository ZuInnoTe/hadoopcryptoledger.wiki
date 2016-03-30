This Hive Serde will be used to represent blocks and transactions from crypto ledgers, such as the Bitcoin Blockchain, as tables in Hive. These tables can then be joined with other tables containing other relevant information, such as stock market movements or weather patterns. The following Hive Serde are available

* Bitcoin
 * BitcoinBlockHiveSerde: Represents information about BitcoinBlock(s) in a table. The identifier is hashMerkleRoot. Does NOT include the transactions.
 * BitcoinTransactionHiveSerde: Represents information about transactions. Can be linked to a BitcoinBlock table via block hashMerkleRoot
    
Hint: It is recommended to select the relevant transactions and blocks from the provided tables and do CTAS to store them in another table using a format suitable for analytics, such as ORC or Parquet.
