# InnoDB
- default engine when creating table, `SHOW ENGINE INNODB STATUS`
- pro:
  - DML operations follows ACID, and has crash-recovery
  - Row-level locking, consistant read
  - primary key
  - foreign key constraints
- crash recovery?
  - for uncommitted: replay with redo log
  - for committed but not written to data file: reconstructed from doublewrite buffer
  - purge when normal shutdown
- use buffer pool to **cache** index and table data in memory when data is accessed. buffer pool is divided into pages, and a linked list of pages. LRU algorithm.
- checksum mechanism helps when reading corrupted file from disk to buffer pool.
- primary key is faster in `where`, `order by`, `group by`, and `join`(need more info)
- insert, update, delete are optimized using changing buff, for the low random I/O operation.
- Adaptive hash index
- compress data and index?
- truncating file-per-table is faster and can reuse disk usage for operation systems
- dynamic row format. BLOB and text is stored outside the page of row data, and it will not go into buffer pool so often.

## best practice
- set primary key
- use join and foreign keys. not the data type in foreign  keys need to be same type
- turn off autocommit?
- group set of related DML statements to transactions
- not using `lock table`, use `select ... for update` to mannual lock one row intend to update.
- enable innodb_file_per_table.(this is default)

## MVCC AND in secondary index


## File System
](https://dev.mysql.com/doc/refman/8.0/en/images/innodb-architecture.png)
### IN-MOMORY structure
#### Buffer Pool
[](https://dev.mysql.com/doc/refman/8.0/en/images/innodb-buffer-pool-list.png)
- in main memory, cash data and index after it is accessed. Get once from disk, many from memory.
- divided into page, and made up of linked list of pages.
- 
- in main memory, cash data and index as accessed.
- divided into page, and made up of linked list of pages.(https://dev.mysql.com/doc/refman/8.0/en/images/innodb-buffer-pool-list.png)
- flush(redo log, undo log, buffer poolfter it i. Get once from disk, many from memory
- double write buffer

#### CHANGE BUFFER
[](https://dev.mysql.com/doc/refman/8.0/en/images/innodb-change-buffer.png)
- special data structure cached secondary index changed when those pages are not in buffer pool.merged later to buffer pool when loadsed.
- In memory, the chan

#### CHANGE BUFFER
[](https://dev.mysql.com/doc/refman/8.0/en/images/innodb-change-buffer.png)
- special data structure cached secondary index changed when those pages are not in buffer pool.merged later to buffer pool when loadsed.
- In memory, the change buffer occupies part of the buffer pool. On disk, the change buffer is part of the system tablespace, where index changes are buffered when the database server is shut down. ? In momory and disk at the same time?
-  Change buffering is not supported for a secondary index if the index contains a descending index column or if the primary key includes a descending index column. 

#### LOG BUFF
an area in memory hold data to be saved to disk log file.
### ON-DISK structure
#### Tables
when using `file_per_table`, mysql create `.ibd` file under data directory.
- row format: dynamic, compressed.
#### INDEX
#### TABLESPACE
#### DOUBLEWRITE BUFFER
#### REDO LOG
#### UNDO LOG
