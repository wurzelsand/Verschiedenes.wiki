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

* Each table has a hidden ROWID column. However, it is recommended to create a column with a PRIMARY KEY, which becomes an alias for ROWID. Each table can have only one PRIMARY KEY. AUTOINCREMENT is optional and prevents a PRIMARY KEY from being reused if its row has been deleted.

* Each column can be assigned a type affinity:

  * integer affinity ("\*INT\*")
  * text affinity ("\*CHAR\*", "\*CLOB\*", "\*TEXT\*")
  * float affinity ("\*REAL\*", "\*FLOA\*", "\*DOUB\*")
  * none affinity / blob affinity ("", "\*BLOB\*")
  * numeric affinity ("\*")

  A type affinity causes an attempt to convert the input  value into one of five storage classes. If it is not  possible without data loss, the input value is  inserted as it is without converting its type.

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
CREATE TABLE
    t2 AS
SELECT
    *
FROM
    t1;
```

Or as temporary table:

```sql
CREATE TEMP TABLE t2 AS
SELECT
    *
FROM
    t1;
```

The values and type affinities are copied, but without constraints (including PRIMARY KEY constraint).

### Alter table

Alter the name of a column:

```sql
ALTER TABLE t
RENAME COLUMN i TO j;
```

Alter the name of a table:

```sql
ALTER TABLE t1
RENAME TO t2;
```

Add a new column to a table:

```sql
ALTER TABLE t
ADD COLUMN i INTEGER;
```

Copy columns from one table to another:

```sql
INSERT INTO
    t2 (x, y)
SELECT
    a,
    b
FROM
    t1;
```

Alter the value of certain cells:

```sql
UPDATE t
SET
    x = 2
WHERE
    y = 'two';
```

Delete specific rows of a table:

```sql
DELETE FROM t
WHERE
    y = 'two';
```

Delete all rows of a table, but keep all columns:

```sql
DELETE FROM t;
```

Delete all rows of a table, one by one:

```sql
DELETE FROM t WHERE 1;
```

### View

A view dynamically mirrors its table.

```sql
CREATE TABLE
    t (p REAL);

CREATE VIEW
    v AS
SELECT
    CAST(p * 100 AS TEXT) || ' %' percent
FROM
    t;

INSERT INTO
    t (p)
VALUES
    (0.1);

SELECT
    *
FROM
    v;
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

SELECT
    rowid,
    *
FROM
    books;

--> rowid  title              author         
--> -----  -----------------  ---------------
--> 1      Frankenstein       Mary Shelley   
--> 2      David Copperfield  Charles Dickens
```

We create an *INDEX* for the column *title* from the table *books*:

```sql
CREATE INDEX books_title ON books (title);
```

An *INDEX* is a table where the entries from the given column (here: *title*) are sorted and stored together with the corresponding *ROWIDs*.

| title             | rowid |
| ----------------- | ----- |
| David Copperfield | 2     |
| Frankenstein      | 1     |

We search for all books with the title "David Copperfield":

```sql
SELECT
    rowid,
    *
FROM
    books
WHERE
    title = 'David Copperfield';
```

Since the entries are already sorted, the searched row can be found much faster if the table consists of many rows.

We create an *INDEX* for the two columns *title* and *author* together from the table *books*:

```sql
CREATE INDEX books_title_author ON books (title, author);
```

*INDEX* is now a table of three columns: *title*, *author*, *rowid*. The rows are sorted first by *title*, rows with the same *title* are sorted by *author*. This has a double advantage:
1. if a query is to filter out rows that contain both a specific *title* and a specific *author*, these rows will be found faster:

    ```sql
    SELECT
        rowid,
        *
    FROM
        books
    WHERE
        title = 'David Copperfield'
        AND author = 'Charles Dickens';
    ```

2. Since *Index* is also a table, switching to the original table can be avoided if the desired column is already in the index. So if a search query is to filter out only rows with a certain *title* and only the values of *author* are of interest, this values can already be found in the index table itself without switching to the original table:

    ```sql
    SELECT
        author
    FROM
        books
    WHERE
        title = 'David Copperfield';
    ```

### Transactions

| Process 1                               | Process 2                               |
| --------------------------------------- | --------------------------------------- |
| `CREATE TABLE t(x TEXT);`               |                                         |
| `BEGIN;`                                |                                         |
| `INSERT INTO t (x) VALUES ('Hello');`   |                                         |
|                                         | `BEGIN IMMEDIATE;`                      |
|                                         | `Runtime error: database is locked (5)` |
|                                         | `BEGIN DEFERRED;`                       |
|                                         | `INSERT INTO t (x) VALUES ('World');`   |
|                                         | `Runtime error: database is locked (5)` |
| `COMMIT;`                               |                                         |
|                                         | `INSERT INTO t (x) VALUES ('World');`   |
|                                         | `COMMIT;                                |
|                                         | `BEGIN IMMEDIATE;`                      |
| `BEGIN;`                                |                                         |
| `INSERT INTO t (x) VALUES ('!');        |                                         |
| `Runtime error: database is locked (5)` |                                         |
| `SELECT * FROM t;`                      |                                         |
| `x`                                     |                                         |
| `----`                                  |                                         |
| `Hello`                                 |                                         |
| `World`                                 |                                         |
|                                         | `COMMIT;`                               |
|                                         | `Runtime error: database is locked (5)` |
| `COMMIT;`                               |                                         |
|                                         | `COMMIT;`                               |

<table>
  <tr>
    <th>Process 1</th>
    <th>Process 2</th>
  </tr>
  <tr>
    <td>
      <pre>CREATE TABLE t(x TEXT);
BEGIN;
INSERT INTO t (x) VALUES ('Hello');</pre>
    </td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>
      <code>
BEGIN IMMEDIATE;<br>
Runtime error: database is locked (5)<br>
BEGIN DEFERRED;<br>
INSERT INTO t (x) VALUES ('World');<br>
Runtime error: database is locked (5)
      </code>
    </td>
  </tr>
  <tr>
    <td>
      <code>
        COMMIT;
      </code>
    </td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>
      <code>
        INSERT INTO t (x) VALUES ('World');<br>
        COMMIT;<br>
        BEGIN IMMEDIATE;
      </code>
    </td>
  </tr>
  <tr>
    <td>      
      <code>
        BEGIN;<br>
        INSERT INTO t (x) VALUES ('!');<br>
        Runtime error: database is locked (5)<br>
        SELECT * FROM t;<br>
        x<br>
        -----<br>
        Hello<br>
        World
      </code>
    </td>
    <td>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>
      <code>
        COMMIT;<br>
        Runtime error: database is locked (5)
      </code>
    </td>
  </tr>
  <tr>
    <td>
      <code>
        COMMIT;
      </code>
    </td>
    <td></td>
  </tr>
  </tr>
    </tr>
    <tr>
    <td></td>
    <td>
      <code>
        COMMIT;
      </code>
    </td>
  </tr>
</table>

`BEGIN IMMEDIATE` prevents other processes from writing to the database, but allows read access. `BEGIN EXCLUSIVE` prevents all access by other processes. `BEGIN DEFERRED` is the default.
