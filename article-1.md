# SQL vs NoSQL

During my previous project and the current project for this Minor, I have used different NoSQL programs and I have also used the 'old' SQL version where you can do actually the same as the NoSQL version, but besides that, there is a difference with these two, in this article I will try to figure out what the main difference is between these two and when to use them.



## Some things to keep in mind when looking at SQL and NoSQL:

1. SQL databases are relational, NoSQL is non-relational
2. SQL databases use structured query language and have a predefined schema, NoSQL databases have dynamic schemas for unstructured data
3. SQL databases are vertically scalable, NoSQL databases are horizontally scalable
4. SQL databases are table-based, while NoSQL databases are document, key-value, graph, or wide-column stores.
5. SQL databases are better for multi-row transactions, NoSQL is better for unstructured data like documents or JSON.


## Getting data from SQL and NoSQL:

some examples to get data from a SQL database:


### Select all

```SQL
SELECT * FROM Customers; --Getting all customers from the customer's table 
  
```

### Where

```SQL
SELECT * FROM Customers where CustomerID = 1;  --Getting all customers from the Customers table where id = 1 
  
```

### Getting unique values (1 value)

```SQL
SELECT DISTINCT Country FROM Customers; -- Getting all countries but distinct returns only the value that we haven't seen before
```

### Operators

```SQL
SELECT * FROM Customers where City  = 'London' AND Country = 'UK' -- Getting all customers where city is london and country is UK

SELECT * FROM Customers where City  = 'London' OR Country = 'UK' -- Getting all customers where city is london or city is UK

SELECT * FROM Customers where NOT Country = 'London' -- Getting all records except that one that lives in London

```

### Insert

```SQL
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country) VALUES ('Cardinal','Tom B. Erichsen','Skagen 21','Stavanger','4006','Norway');
-- Insert data into the customers table with their desired values
```

### Update

```SQL
UPDATE Customers SET CustomerName= 'Robert', Country = 'The Netherlands'
WHERE CustomerID = 93 -- Update the data where customerID is 93
```

### Delete

```SQL
DELETE FROM Customers WHERE CustomerID = 93;
```

### Joins

Getting data from other tables with their Primary key

```SQL
SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
JOIN Customers
ON Orders.CustomerID=Customers.CustomerID;
```

## NoSQL (Mongodb)

```JS
db.collectionName.find()
```

### Operators

```JS
db.inventory.find( {
    $and: [
        { $or: [ { qty: { $lt : 10 } }, { qty : { $gt: 50 } } ] },
        { $or: [ { sale: true }, { price : { $lt : 5 } } ] }
    ]
} )


db.inventory.find( { qty: { $ne: 20 } } )

```

### Insert

```JS
    const insertuser = await db.get().collection('user').insertOne({
      'username': createUsername,
      'password': passwordHash,
      'email': createEmail,
      'gender': '',
      'age': Math.floor(Math.random() * 30) + 20,
      'city': 'nowhere',
      'characteristics': ['none', 'none', 'none'],
      'picture': 'photo-dummy.png',
      'likes': [],
      'dislikes': [],
      'verified': false,
      'reqreset': false,
    });
```

### Update

```JS
  const updateUser = await db.get().collection('user').updateOne({
    '_id': objectId(token),
  }, {
    $set: {
      'reqreset': false,
      'password': passwordHash,
    },
  });
```

### Delete

```JS
db.get().collection('first-login').deleteOne({
      '_id': objectId(req.session.user._id),
      'email': req.session.user.email,
    });
```

### Join/Lookup

```js
{
   $lookup:
     {
       from: <collection to join>,
       localField: <field from the input documents>,
       foreignField: <field from the documents of the "from" collection>,
       as: <output array field>
     }
}
```
The operation would correspond to the following pseudo-SQL statement:

```SQL
SELECT *, <output array field>
FROM collection
WHERE <output array field> IN (SELECT *
                               FROM <collection to join>
                               WHERE <foreignField>= <collection.localField>);
```

## The Language

### SQL

SQL databases are using the structured query language (SQL) for defining and manipulating data.

### NoSQL

NoSQL has its own language within the program that you are using, for example, if you install it on Javascript you can add data to the database with the syntax of javascript, if you install it on python or any other programming language you can write your own programming language code style to put data inside the database.


### Diffrent SQL databases/hosts

- Oracle
- Microsoft SQL server
- PostgreSQL


### Diffrent NoSQL databases/hosts

- MongoDB
- Apache Cassandra
- Firebase



### When to use SQL instead of NoSQL

1. You're working with complex queries and reports
2. You have a high transaction application
3. You don't anticipate a lot of changes or growth


### When to use NoSQL instead of SQL

1. You are constantly adding new features, functions, data types
2. You are not concerned about data consistency and 100% data integrity
3. You have a lot of data, many different data types, and your data needs will grow over time




### my opinion about using SQL or NoSQL

I think the use of SQL is much better while you are working on much bigger projects or even projects that you keep developing for a long period of time, meanwhile, I will prefer the NoSQL variant when you are needing a database for a shorter period of time or if you don't really rely on the relational database structure.

The difference between those two became clearer each time I made a project with NoSQL, and since I already had some experiences in MYSQL it came as confusion at first, because I know how to get the data from the MySQL point of view, but I couldn't get the data from the database with the NoSQL variant.

#### Setup

I think the MySQL setup is better than the NoSQL version, because for example taking firebase you are losing a lot of time when you try to set it up at first, needing multiple permissions in your google cloud before you can even start, with SQL you just have the install the MySQL software from the official website, and you are good to go, even if you want multiple databases, it is very easy to have an easy to go.

![sql](assets/sql.png)

An example of a database I made within SQL, as you can see this database contains a lot of databases and tables, which are connected with other values from another table.

![sql](assets/firebase.png)

Above you can see an easier implementation of firebase, this database simply holds the wins of the user, which ID is automatically being generated by the UUID4

To get information from both databases is different, in my opinion, the best way to obtain your data across multiple tables would be the SQL variant, simply because you can write/fire your own queries that you define by yourself, the NoSQL variant has pre-written SQL statements that you can adjust. Sometimes this can cause a bit of a puzzle if you are new to NoSQL.


### Sources

$lookup (aggregation) — MongoDB Manual. (n.d.). MongoDB. Retrieved May 4, 2021, from https://docs.mongodb.com/manual/reference/operator/aggregation/lookup/


db.collection.deleteOne() — MongoDB Manual. (n.d.). Mongodb. Retrieved May 4, 2021, from https://docs.mongodb.com/manual/reference/method/db.collection.deleteOne/#mongodb-method-db.collection.deleteOne

R. (n.d.). RowinRuizendaal/Chubby-racoon. GitHub. Retrieved May 4, 2021, from https://github.com/RowinRuizendaal/Chubby-racoon/blob/master/routes/src/introduce.js

Smallcombe, M. (2018, November 29). SQL vs NoSQL: 5 Critical Differences. Xplenty. https://www.xplenty.com/blog/the-sql-vs-nosql-difference/#:%7E:text=SQL%20databases%20are%20relational%2C%20NoSQL%20are%20non%2Drelational.&text=NoSQL%20databases%20have%20dynamic%20schemas,graph%20or%20wide%2Dcolumn%20stores.

When to Use SQL vs. NoSQL. (n.d.). Integrant. Retrieved May 4, 2021, from https://integrant.com/blog/when-to-use-sql-vs-nosql/



