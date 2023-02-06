# SQLite

## Running sqlite3 from command line

```
sqlite3 test.db
```

```
.header on
.mode column
.nullvalue [NULL]

CREATE TABLE t(i, j);
INSERT INTO t VALUES (1, 'one');
INSERT INTO t(i) VALUES (2);
SELECT * FROM t;
i  j     
-  ------
1  one   
2  [NULL]

UPDATE t SET j = 'two' WHERE i = 2;
SELECT * FROM t;
i  j  
-  ---
1  one
2  two

DELETE FROM t WHERE 1; -- remove all rows from table
SELECT * FROM t;

.table -- table still exists
t

DROP TABLE t; -- remove entire table
.table
```