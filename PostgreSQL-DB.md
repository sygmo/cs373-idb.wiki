**Get PostgreSQL for Mac Users:** http://postgresapp.com/

**PostgresSQL website: ** http://www.postgresql.org/about/

# What is PostgreSQL?

PostgreSQL is an open source object-relational database system.

PostgreSQL runs on many different operating systems such as: Linux, Unix, Mac OS X, and Windows. It obeys ACID needs such as Atomicity, Consistency, Isolation, Durability that guarantee the database transactions are guaranteed to be reliable. Inside of the database, there are many data types that PostgreSQL supports. Some of the data types include: INTEGER, BOOLEAN, CHAR, and VARCHAR. PostgreSQL also stores binary large objects like pictures and videos. PostgreSQL has different interfaces that support several languages including Python, Java, and C.

# How We're Using PostgreSQL:
SQLAlchemy is a data-mapper that maps object relations to a database.

Models of data objects are first created. For example, creating a family class with family attributes. Once all the models are created, the config file helps map SQLAlchemy to the designated database. SQLAlchemy can use various databases such as SQlite, PostgreSQL, and Oracle. We designate the type of database we're using with the attribute: SQLALCHEMY_DATABASE_URI

We create our database in our db_create file. The db_create file links our database to our Flask app. Data is parsed from places like wikipedia. Then, data is added into our database. After the database is created, queries can be made into the database. 
