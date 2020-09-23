1. Three layer of MySQL  
![](https://learning.oreilly.com/library/view/high-performance-mysql/9781449332471/figs/web/hsql_0101.png)
- the connection layer. mainly used for authentication, connection management.
- server level layer: query parsing, analysis, optimization, query cache(deprecated after v8.0), all built-in functions. Also all cross storage engine lives at this level, such as views, triggers.
- storage engine, accept requests from server layer to store and retrieval data

2. server layer optimization examples
- which index to use
- order of tables to read

3. Does storage engine affect query optimization?  
    yes. So changes can be made to improve performance. 

4. What is query cache?  
    MySQL caches only `select` statement and it's result.If the query is identical to any cached statement, the result is returned without sql parse. But v8.0 deprecated this feature, why?

5. Read lock and write lock in storage engine  
    Read lock is shared while write lock blocks both read and write query. Write lock has higher priority then read lock. So what happens if first read then write, will write be blocked?

6. Table lock and row lock.  
    `Table lock` locks the whole table,  `read` and `write` operations is not allowed. Server layer can have `Table lock` too, for example , the `ALTER TABLE` statement.  
    Row lock locks the need row.
    `Row lock` only exists in storage engine. 

7. What is ACID in transaction?  
    `A` stands for `Atomicity`. The entire transaction is a single unit.   
    `C` stands for `consistency`. There are only two status for transaction - before and after. No middle status.  
    `I` stands for `Isolation`. The result of transaction is usually invisable to other transaction until complete. This depends the isolation level.    
    `D` stands for `durability`. The transaction will be written to disk so the changed will be permanent.
    
    Performance will be affected.

1.  Four isolation level. Note different storage engine may behave sightly different.
    
    Read uncommitted: transactions can read other uncommitted transactions' result. Used rare. Dirty Read  

    Read committed: transactions can only read other committed transactions' result when it begins. So run the same statement twice may get different result. If in a transaction we read one row and later another committed transaction changed it, then we will read the updated value.

    Repeatable read: rows read will be the same in the whole transaction. So if a committed transaction happened in this transaction, the read data will still be the same. The difference between RC and RR is explained [here](https://stackoverflow.com/a/48806280).

    serializable: transaction are forced ordered to execute. Not used often too.



10. dead lock, why happen and how to solve
    
    Two or more transactions hold and request lock of same resource. Often a cycle of dependencies.

    Solve:
    
    1. notice cycle of dependencies and return error instantly.
    2. roll back one transaction which has fewest exclusive clocks.

    Must solve with roll back transactions.

11. what is transaction logging. 
    when updating data, first change the in-memory copy of data, then append record of changes to transaction log which is on disk, later read transaction log and save to disk. Pro is save time so db don't need to write every transaction to disk which is slow. Also append is faster. The whole process includes twice disk operations.

12. autocommit

    autocommit is 1, each query is a single transaction.

    autocommit is 0, all query is in a transaction until explicitly use `commit` or `rollback`.
13. transaction exists in storage engine not server level
1. innodb can get lock in any time during transaction, but only release all locks after end.
1. Better not to mix storage engine in one transaction.
14. mvcc and number, for rc and rr
15. filesystem
16. inodb overview

17. we can call database `schema`