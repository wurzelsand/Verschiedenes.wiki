# SQLite

## Running sqlite3 from command line

[Try online](https://sqlite.org/fiddle/index.html) or <kbd>sqlite3 test.db</kbd>.

```
.header on
.mode column
.nullvalue [NULL]

DROP TABLE IF EXISTS t;
CREATE TABLE IF NOT EXISTS t(i, j);
INSERT INTO t VALUES (1, 'one');
INSERT INTO t(i) VALUES (2);
SELECT * FROM t;
> i  j     
> -  ------
> 1  one   
> 2  [NULL]

UPDATE t SET j = 'two' WHERE i = 2;
SELECT * FROM t;
> i  j  
> -  ---
> 1  one
> 2  two

DELETE FROM t; -- remove all rows from table
SELECT * FROM t;
>
.table -- table t (empty) still exists
> t

DROP TABLE t; -- remove entire table
.table -- table t no longer exists
>
```

### PRIMARY KEYS and type affinity

[https://www.sqlite.org/datatype3.html](https://www.sqlite.org/datatype3.html)

* Each table has a hidden ROWID column. However, it is recommended to create a column with a PRIMARY KEY, which becomes an alias for ROWID. Each table can have only one PRIMARY KEY. AUTOINCREMENT is optional and prevents a PRIMARY KEY from being reused if its row has been deleted.

* Each column can be assigned a type affinity:

  * integer affinity ("\*INT\*")
  * text affinity ("\*CHAR\*", "\*CLOB\*", "\*TEXT\*")
  * float affinity ("\*REAL\*", "\*FLOA\*", "\*DOUB\*")
  * none affinity / blob affinity ("", "\*BLOB\*")
  * numeric affinity ("\*")

  A type affinity causes an attempt to convert the input value into one of five storage classes. If this is not possible without losing data, the input value is inserted without converting its type.

  ```sql
  CREATE TABLE
      t (id INTEGER PRIMARY key, v);  
  INSERT INTO t (v) VALUES (3);  
  INSERT INTO t (v) VALUES (3.0);  
  INSERT INTO t (v) VALUES ("3");  
  INSERT INTO t (v) VALUES (x'1000');  
  INSERT INTO t (v) VALUES (NULL);  
  SELECT
      *,
      typeof (v)
  FROM
      t;
  ```
  
  ```
  id  v       typeof(v)
  --  ------  ---------
  1   3       integer  
  2   3.0     real     
  3   3       text     
  4           blob     
  5   [NULL]  null
  ```

  * A `BLOB` (short for binary large object) is a data type that can be used to store binary data.
  
  *  `NUMERIC` means `integer` or `real`.

Creating table with PRIMARY KEY and type affinities:

```
CREATE TABLE t
(
    id INTEGER PRIMARY KEY,
    none,
    integer INTEGER,
    text TEXT,
    blob BLOB,
    float FLOAT,
    numeric NUM
);

INSERT INTO t(
    none,
    integer,
    text,
    blob,
    float,
    numeric
)
VALUES
(
    NULL,
    42,
    'fortytwo',
    x'1234567890ABCDEF',
    3.14,
    314e-2
);

SELECT * FROM t;
> id  none    integer  text      blob   float  numeric
> --  ------  -------  --------  -----  -----  -------
> 1   [NULL]  42       fortytwo         3.14   3.14
```

### Strict tables

```sql
CREATE TABLE t (a INT, b REAL, c TEXT, d BLOB, e ANY) STRICT;
INSERT INTO t (a) VALUES (3);
INSERT INTO t (a) VALUES (3.1); -- Runtime error: cannot store REAL value in INT column t.a (19)
```

### Constraints

Column constraints:

```sql
CREATE TABLE
    t (
        i INTEGER NOT NULL,
        j INTEGER DEFAULT -1 NOT NULL,
        k INTEGER CHECK (
            k >= 0
            AND k <= 100
        )
    );

INSERT INTO
    t (i, k)
VALUES
    (0, -1);
```

```
Runtime error: CHECK constraint failed: k >= 0 and k <= 100 (19)
```

Table constraints:

```sql
CREATE TABLE
    chess (
        column TEXT NOT NULL,
        row INTEGER NOT NULL,
        token TEXT,
        PRIMARY KEY (column, row) -- table constraint (column name omitted)
    );

INSERT INTO
    chess (column, row)
VALUES
    ('a', 1);

INSERT INTO
    chess (column, row)
VALUES
    ('a', 1); -- already existing: error
```

```
Runtime error: UNIQUE constraint failed: chess.column, chess.row (19)
```

### Create a table with values from an existing table

```sql
CREATE TABLE t2 AS SELECT * FROM t1;
```

Or as temporary table:

```sql
CREATE TEMP TABLE t2 AS SELECT * FROM t1;
```

The values and type affinities are copied, but without constraints (including PRIMARY KEY constraint).

### Alter table

Alter the name of a column:

```sql
ALTER TABLE t RENAME COLUMN i TO j;
```

Alter the name of a table:

```sql
ALTER TABLE t1 RENAME TO t2;
```

Add a new column to a table:

```sql
ALTER TABLE t ADD COLUMN i INTEGER;
```

Copy columns from one table to another:

```sql
INSERT INTO t2 (x, y) SELECT a, b FROM t1;
```

Alter the value of certain cells:

```sql
UPDATE t SET x = 2 WHERE y = 'two';
```

Delete specific rows of a table:

```sql
DELETE FROM t WHERE y = 'two';
```

Delete all rows of a table, but keep all columns:

```sql
DELETE FROM t;
```

Delete all rows of a table, one by one:

```sql
DELETE FROM t WHERE 1;
```

The [`VACUUM`](https://www.sqlite.org/lang_vacuum.html) command rebuilds the database file, repacking it into a minimal amount of disk space:

```sql
VACUUM;
```

### View

A view dynamically mirrors its table.

```sql
CREATE TABLE t (p REAL);

CREATE VIEW v AS SELECT CAST(p * 100 AS TEXT) || ' %' percent FROM t;

INSERT INTO t (p) VALUES (0.1);

SELECT * FROM v;
```

```
percent
-------
10.0 % 
```

### Index

[https://sqlite.org/queryplanner.html](https://sqlite.org/queryplanner.html)

Let *books* be a given table:

```sql
CREATE TABLE
    books (title text, author text);

INSERT INTO
    books (title, author)
VALUES
    ('Frankenstein', 'Mary Shelley');

INSERT INTO
    books (title, author)
VALUES
    ('David Copperfield', 'Charles Dickens');

SELECT rowid, * FROM books;

--> rowid  title              author         
--> -----  -----------------  ---------------
--> 1      Frankenstein       Mary Shelley   
--> 2      David Copperfield  Charles Dickens
```

We create an *INDEX* for the column *title* from the table *books*:

```sql
CREATE INDEX books_title ON books (title);
```

An *INDEX* is a table where the entries from the given column (here: *title*) are sorted and then stored together with their corresponding *ROWIDs*.

| title             | rowid |
| ----------------- | ----- |
| David Copperfield | 2     |
| Frankenstein      | 1     |

We search for all books with the title "David Copperfield":

```sql
SELECT rowid, * FROM books WHERE title='David Copperfield';
```

Since the entries are already sorted, the searched row can be found much faster if the table consists of many rows.

We create an *INDEX* for the two columns *title* and *author* together from the table *books*:

```sql
CREATE INDEX books_title_author ON books (title, author);
```

*INDEX* is now a table of three columns: *title*, *author*, *rowid*. The rows are sorted first by *title*, rows with the same *title* are sorted by *author*. This has a double advantage:
1. If a query is to filter out rows that contain both a specific *title* and a specific *author*, these rows will be found faster:

    ```sql
    SELECT rowid, *
    FROM
        books
    WHERE
        title = 'David Copperfield'
        AND author = 'Charles Dickens';
    ```

2. Since *Index* is also a table, switching to the original table can be avoided if the desired column is already in the index. So if a search query is to filter out only rows with a certain *title* and only the values of *author* are of interest, this values can already be found in the index table itself without switching to the original table:

    ```sql
    SELECT author
    FROM
        books
    WHERE
        title = 'David Copperfield';
    ```

### Transactions

<table>
  <tr>
    <th>Process 1</th>
    <th>Process 2</th>
  </tr>
  <tr>
    <td>
<pre>
CREATE TABLE t(x TEXT);
BEGIN;
INSERT INTO t (x) VALUES ('Hello');
</pre>
    </td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>
<pre>
BEGIN IMMEDIATE;
Runtime error: database is locked (5)
BEGIN DEFERRED;
INSERT INTO t (x) VALUES ('World');
Runtime error: database is locked (5)
</pre>
    </td>
  </tr>
  <tr>
    <td>
<pre>
COMMIT;
</pre>
    </td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>
<pre>
INSERT INTO t (x) VALUES ('World');
COMMIT;
BEGIN IMMEDIATE;
</pre>
    </td>
  </tr>
  <tr>
    <td>      
<pre>
BEGIN;
INSERT INTO t (x) VALUES ('!');
Runtime error: database is locked (5)
SELECT * FROM t;
x
-----
Hello
World
</pre>
    </td>
    <td>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>
<pre>
COMMIT;
Runtime error: database is locked (5)
</pre>
    </td>
  </tr>
  <tr>
    <td>
<pre>
COMMIT;
</pre>
    </td>
    <td></td>
  </tr>
  </tr>
    </tr>
    <tr>
    <td></td>
    <td>
<pre>
COMMIT;
</pre>
    </td>
  </tr>
</table>

`BEGIN IMMEDIATE` prevents other processes from writing to the database, but allows read access. `BEGIN EXCLUSIVE` prevents all access by other processes. `BEGIN DEFERRED` is the default.

### Savepoints

```sql
CREATE TABLE t (x);
INSERT INTO t (x) VALUES (1);
SAVEPOINT a;
INSERT INTO t (x) VALUES (2);
SAVEPOINT b;
ROLLBACK TO a;
SELECT * FROM t;

--> x
--> -
--> 1

ROLLBACK TO b;

--> Runtime error: no such savepoint: b

RELEASE a;
ROLLBACK TO a;

--> Runtime error: no such savepoint: a
```

### Select

* The rows of an SQL table have no defined order.

#### Join columns

* `INNER JOIN`, `LEFT OUTER JOIN` and `CROSS JOIN` join columns. `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT` join rows.

**t1**:

| i   | c   |
| --- | --- |
| 1   | a   |
| 2   | b   |
| 2   | c   |
| 3   | d   |
| 4   | e   |

**t2**:

| j   | d   |
| --- | --- |
| 1   | f   |
| 2   | g   |
| 3   | h   |

`SELECT * FROM t1 JOIN t2 ON i=j;`:

| i   | c   | j   | d   |
| --- | --- | --- | --- |
| 1   | a   | 1   | f   |
| 2   | b   | 2   | g   |
| 2   | c   | 2   | g   |
| 3   | d   | 3   | h   |

`SELECT * FROM t1 LEFT OUTER JOIN t2 ON i=j;`:

| i   | c   | j   | d   |
| --- | --- | --- | --- |
| 1   | a   | 1   | f   |
| 2   | b   | 2   | g   |
| 2   | c   | 2   | g   |
| 3   | d   | 3   | h   |
| 4   | e   | -   | -   |

`SELECT * FROM t1 CROSS JOIN t2;`:

| i   | c   | j   | d   |
| --- | --- | --- | --- |
| 1   | a   | 1   | f   |
| 1   | a   | 2   | g   |
| 1   | a   | 3   | h   |
| 2   | b   | 1   | f   |
| 2   | b   | 2   | g   |
| 2   | b   | 3   | h   |
| 2   | c   | 1   | f   |
| 2   | c   | 2   | g   |
| 2   | c   | 3   | h   |
| 3   | e   | 1   | f   |
| 3   | e   | 2   | g   |
| 3   | e   | 3   | h   |

After renaming column `j` to `i` of table `t2`:

**t1**:

| i   | c   |
| --- | --- |
| 1   | a   |
| 2   | b   |
| 2   | c   |
| 3   | d   |
| 4   | e   |

**t2**:

| i   | d   |
| --- | --- |
| 1   | f   |
| 2   | g   |
| 3   | h   |

These two commands do the same here:

```sql
SELECT * FROM t1 JOIN t2 USING (i);
SELECT * FROM t1 NATURAL JOIN t2;
```

| i   | c   | d   |
| --- | --- | --- |
| 1   | a   | f   |
| 2   | b   | g   |
| 2   | c   | g   |
| 3   | d   | h   |

#### Join rows

`t1`:

| x   |
| --- |
| a   |
| b   |

`t2`:

| y   |
| --- |
| b   |
| c   |

```sql
SELECT x FROM t1 UNION ALL SELECT y FROM t2;

---> x
---> -
---> a
---> b
---> b
---> c
```

```sql
SELECT x FROM t1 UNION SELECT y FROM t2;

---> x
---> -
---> a
---> b
---> c
```

```sql
SELECT x FROM t1 INTERSECT SELECT y FROM t2;

--> x
--> -
--> b
```

```sql
SELECT x FROM t1 EXCEPT SELECT y FROM t2;

--> x
--> -
--> a
```

#### GROUP BY

```sql
SELECT * FROM t;

--> a   b
--> --  -
--> 11  1
--> 11  3
--> 12  2
--> 12  7
--> 12  8
```

```sql
SELECT a, SUM(b) FROM t GROUP BY a;

--> a   SUM(b)
--> --  ------
--> 11  4     
--> 12  17

SELECT a, COUNT(b) FROM t GROUP BY a HAVING a=12;

--> a   COUNT(b)
--> --  --------
--> 12  3
```

#### Eliminate duplicate rows

| ROWID | a   | b    |
| ----- | --- | ---- |
| 1     | 1   | 2    |
| 2     | 1   | 2    |
| 3     | 1   | NULL |

```sql
SELECT DISTINCT * FROM t;

--> a  b     
--> -  ------
--> 1  2     
--> 1  [Null]
```

#### Sort by column

| x   |
| --- |
| aa  |
| ää  |
| AA  |
| ÄÄ  |
| oo  |
| oe  |
| öö  |
| zz  |
| 99  |
| %%  |

```sql
SELECT * FROM t ORDER BY x;

--> x 
--> --
--> %%
--> 99
--> AA
--> aa
--> oe
--> oo
--> zz
--> ÄÄ
--> ää
--> öö
```

* Sorting considering locales are not possible in standard sqlite.

#### Compare text

```sql
PRAGMA case_sensitive_like = 1;
SELECT 'a' LIKE 'A';

--> 'a' LIKE 'A'
--> ------------
--> 0

PRAGMA case_sensitive_like = 0; -- default
SELECT 'a' LIKE 'A';

--> 'a' LIKE 'A'
--> ------------
--> 1
```

`%` will match zero or more characters:

```sql
SELECT  'sqlite' LIKE '%ite%';

--> 'sqlite' LIKE '%ite%'
--> ---------------------
--> 1
```

`_` will match exactly one character:

```sql
SELECT 'sqlite' LIKE 'sql_te';

--> 'sqlite' LIKE 'sql_te'
--> ----------------------
--> 1
```

Define escape character:

```sql
SELECT '100%' LIKE '%\%' ESCAPE '\';

--> '100%' LIKE '%\%' ESCAPE '\'
--> ----------------------------
--> 1
```

### Common table expression (CTE)

non-recursive:

```sql
WITH temp(x) AS (SELECT 1) SELECT * FROM temp;

--> x
--> -
--> 1

WITH temp(x) AS (SELECT 1 UNION ALL SELECT 2)
    SELECT * FROM temp;

--> x
--> -
--> 1
--> 2
```

recursive:

```sql
WITH RECURSIVE
    temp (x) AS (
        SELECT
            1
        UNION ALL
        SELECT
            x + 1
        FROM
            temp
        LIMIT
            5
    )
SELECT * FROM temp;

--> x
--> -
--> 1
--> 2
--> 3
--> 4
--> 5
```

* First, the table `temp` receives the value 1. Then `SELECT` goes through the table `temp` row by row, starting with its first value `x = 1`.

* The keyword `RECURSIVE` seems to be optional.

or

```sql
WITH RECURSIVE
    temp (x) AS (
        SELECT
            1
        UNION ALL
        SELECT
            x + 1
        FROM
            temp
        WHERE
            x < 5
    )
SELECT * FROM temp;

--> x
--> -
--> 1
--> 2
--> 3
--> 4
--> 5
```

#### Fill table with random integers

```sql
WITH RECURSIVE
    tmp (x) AS (
        SELECT
            NULL
        UNION ALL
        SELECT
            random ()
        FROM
            tmp
        LIMIT
            10
    )
SELECT x FROM tmp;
```

```
x                   
--------------------
[Null]              
-5097076810546540253
6654466146322189034 
-2419349024522488108
-6625283126681668566
-7448862363541062412
-2355660406820733068
8887236038923966747 
-6027921277373597832
-4591840779001718342
```

* We look at this part from above:

    ```sql
    SELECT
        random ()
    FROM
        tmp
    LIMIT
        10
    ```

    Here we do not necessarily need the table `tmp`. We could choose any table, as long as it consists of at least 10 rows in the end.


Fill the table `t` with 9 random numbers between 0 and 99:

```sql
CREATE TABLE
    t (id INTEGER PRIMARY KEY, x INTEGER NOT NULL);

WITH RECURSIVE
    tmp (x) AS (
        SELECT
            NULL
        UNION ALL
        SELECT
            abs(random()) % 100
        FROM
            tmp
        LIMIT
            10
    )
INSERT INTO t (x) SELECT x FROM tmp WHERE x IS NOT NULL;

SELECT * FROM t;
```

```
id  x 
--  --
1   12
2   88
3   34
4   3 
5   46
6   7 
7   40
8   34
9   84
```


