Part 7 of HTB **Introduction to Web Applications**, section 13: **Databases**. If the web server (Part 6) is the front desk, the database is the filing room behind it, and it's where the valuable stuff lives. The lab answer is hidden.

## 1. Why web apps need databases

A database stores everything the app needs to remember: **assets** (images, files), **content** (posts, updates) and **user data** (usernames, password hashes, emails). It's what lets a page show *your* profile and *your* messages instead of the same page for everyone.

Developers pick a database based on four things:

| Need | Question it answers |
|---|---|
| **Speed** | How fast can it store and fetch data? |
| **Size** | Can it hold huge amounts of data? |
| **Scalability** | Will it keep up as the app grows? |
| **Cost** | Licence and hosting price |

## 2. Relational (SQL) databases

Relational databases store data in **tables** made of **rows** (records) and **columns** (fields), like linked spreadsheets. Every table follows a fixed structure called a **schema**.

Tables are connected through **keys**:

- A **primary key** uniquely identifies each row (usually `id`).
- A **foreign key** in another table points back to it.

The module's example:

```text
users                                   posts
+----+----------+------------+          +----+---------+------------+-----------+
| id | username | first_name |          | id | user_id | date       | content   |
+----+----------+------------+          +----+---------+------------+-----------+
|  1 | admin    | Alice      |  <----   |  1 |       1 | 2026-12-09 | Hello!    |
|  2 | tides    | Zhi Hao    |  <----   |  2 |       2 | 2026-12-09 | Day 9 ... |
+----+----------+------------+          +----+---------+------------+-----------+
```

`posts.user_id` points to `users.id`, so the database can **join** the two tables and answer "show every post with its author's name" without storing the name twice:

```sql
SELECT users.username, posts.content
FROM posts
JOIN users ON posts.user_id = users.id;
```

That linking is the "relational" in relational database. You talk to all of them in **SQL (Structured Query Language)**.

| Database | Notes |
|---|---|
| **MySQL** | Free and open-source, everywhere on the web (the "M" in LAMP) |
| **MSSQL** | Microsoft's, usually alongside Windows Server and IIS (WINS) |
| **Oracle** | Enterprise-grade and expensive |
| **PostgreSQL** | Free, open-source and very extensible |

Others: **SQLite** (a whole database in one file, common in apps and phones), **MariaDB** (a fork of MySQL), and cloud versions like **Amazon Aurora** and **Azure SQL**.

## 3. Non-relational (NoSQL) databases

NoSQL databases **don't use tables, rows and fixed schemas**. They store data in whatever model fits it best, which makes them flexible and easy to scale out across many servers. The four common models:

| Model | How it stores data | Example |
|---|---|---|
| **Key-value** | A giant dictionary: each key maps to a value | Redis, Amazon DynamoDB |
| **Document-based** | Each record is a **JSON** document, with fields that can differ between documents | MongoDB, CouchDB |
| **Wide-column** | Tables where each row can have its own set of columns | Apache Cassandra |
| **Graph** | Nodes and the relationships between them | Neo4j |

A key-value store looks like this:

```json
{
  "100001": { "date": "01-01-2021", "content": "Welcome to this web application." },
  "100002": { "date": "02-01-2021", "content": "This is the first post on this web app." }
}
```

And the same data as a document in MongoDB would add metadata fields like `_id`, with the rest stored much the same way.

| Database | Notes |
|---|---|
| **MongoDB** | The most common NoSQL database, document-based (JSON) |
| **Elasticsearch** | Built for searching and analysing huge datasets very fast (logs, site search) |
| **Apache Cassandra** | Spreads data across many servers so it keeps running when some fail |

### SQL vs NoSQL in one table

| | SQL | NoSQL |
|---|---|---|
| Structure | Tables, fixed schema | Flexible: key-value, documents, columns, graphs |
| Relationships | Built in (keys, joins) | Usually handled by the app |
| Scaling | Usually a bigger server | Usually more servers |
| Good for | Structured data, transactions (banking, orders) | Huge, fast-changing or varied data (feeds, logs, caching) |

## 4. How a web app uses its database

The database is installed on the back-end server, and the app's code connects to it. In a PHP app with MySQL, it looks roughly like this:

```php
$conn = new mysqli("localhost", "user", "pass");   // connect
$sql  = "CREATE DATABASE database1";
$conn->query($sql);                                // run a query
```

Then the app reads data based on what the user asks for, for example a search box:

```php
$searchInput = $_POST['findUser'];
$query  = "SELECT * FROM users WHERE name LIKE '%$searchInput%'";
$result = $conn->query($query);
```

### Security angle: this is where SQL injection comes from

Look at that second snippet. The user's input is **pasted straight into the SQL query**. If I search for something containing a `'`, I close the string early and start writing my own SQL. A classic test input:

```text
' OR '1'='1
```

turns the query into one where the `WHERE` condition is always true, so it returns **every user**. From there, attackers can dump tables, bypass logins or sometimes read files on the server. This is the SQL injection from Part 1, and the reason a `500` error after typing `'` (Part 6) is such a good clue.

The fix is **prepared statements** (parameterised queries), which send the query and the data separately so the input can never become code:

```php
$stmt = $conn->prepare("SELECT * FROM users WHERE name LIKE ?");
$like = "%" . $searchInput . "%";
$stmt->bind_param("s", $like);
$stmt->execute();
```

It's the same root cause as XSS (Part 4): **user input treated as code instead of data.** Only the language changes: HTML/JavaScript there, SQL here.

NoSQL isn't immune either. **NoSQL injection** abuses query operators, like sending `{"$ne": null}` as a password in MongoDB so the check becomes "password is not empty", which is true for everyone.

### Honest notes

- **"NoSQL doesn't use schemas"** is mostly true but simplified. Many NoSQL databases support optional schema validation (MongoDB does), and the app usually still expects a structure. The real difference is that the database doesn't *force* one.
- **"MongoDB is free and open-source"** needs an asterisk. Since 2018 it uses the **SSPL** licence, which the Open Source Initiative doesn't accept as open-source. It's free to use, but "source-available" is the more accurate term.
- **MySQL as "the most commonly used database"** depends on the survey. It's still huge on the web, but developer surveys in recent years have put **PostgreSQL** ahead.
- **Cassandra "gracefully handles faulty values"** is an odd way to put it. Its real strength is **fault tolerance**: it copies data across many servers with no single point of failure, so losing a few machines doesn't take it down.

## 5. The lab question (no answer)

- **What type of database is Google's Firebase Database?** Look at how Firebase stores its data (its documentation shows examples). Is it tables with rows and columns, or something like the JSON examples above? Match it to one of the two families.

## Cheat sheet

```text
Relational (SQL): tables, rows, columns, fixed schema, primary/foreign keys, JOINs
  MySQL · MSSQL · Oracle · PostgreSQL · SQLite · MariaDB · Aurora · Azure SQL
NoSQL: key-value (Redis) · document/JSON (MongoDB) · wide-column (Cassandra) · graph (Neo4j)
  + Elasticsearch (search) · CouchDB · DynamoDB
App → connects to DB → builds queries from user input
Input pasted into SQL = SQL injection  (' OR '1'='1)
Fix: prepared statements / parameterised queries
NoSQL injection: operators like {"$ne": null}
Same root cause as XSS: input treated as code
```

*Introduction to Web Applications: about 76% done. Next: development frameworks and APIs.*

— Tides
