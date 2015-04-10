**Get PostgreSQL for Mac Users:** http://postgresapp.com/
**PostgrewSQL website: **http://www.postgresql.org/about/

# What is PostgreSQL?

 (part of this is from the PostgreSQL website)

PostgreSQL is a powerful, open source object-relational database system. It has more than 15 years of active development and a proven architecture that has earned it a strong reputation for reliability, data integrity, and correctness. It runs on all major operating systems, including Linux, UNIX (AIX, BSD, HP-UX, SGI IRIX, Mac OS X, Solaris, Tru64), and Windows. It is fully ACID compliant, has full support for foreign keys, joins, views, triggers, and stored procedures (in multiple languages). It includes most SQL:2008 data types, including INTEGER, NUMERIC, BOOLEAN, CHAR, VARCHAR, DATE, INTERVAL, and TIMESTAMP. It also supports storage of binary large objects, including pictures, sounds, or video. It has native programming interfaces for C/C++, Java, .Net, Perl, Python, Ruby, Tcl, ODBC, among others, and exceptional documentation.

# Why use PostgreSQL? 

(part of this is from the PostgreSQL website)

[1] Highly Customizable

PostgreSQL runs stored procedures in more than a dozen programming languages, including Java, Perl, Python, Ruby, Tcl, C/C++, and its own PL/pgSQL, which is similar to Oracle's PL/SQL. Included with its standard function library are hundreds of built-in functions that range from basic math and string operations to cryptography and Oracle compatibility. Triggers and stored procedures can be written in C and loaded into the database as a library, allowing great flexibility in extending its capabilities. Similarly, PostgreSQL includes a framework that allows developers to define and create their own custom data types along with supporting functions and operators that define their behavior. As a result, a host of advanced data types have been created that range from geometric and spatial primitives to network addresses to even ISBN/ISSN (International Standard Book Number/International Standard Serial Number) data types, all of which can be optionally added to the system.

[2.]Open Source
Best of all, PostgreSQL's source code is available under a liberal open source license: the PostgreSQL License. This license gives you the freedom to use, modify and distribute PostgreSQL in any form you like, open or closed source. Any modifications, enhancements, or changes you make are yours to do with as you please. As such, PostgreSQL is not only a powerful database system capable of running the enterprise, it is a development platform upon which to develop in-house, web, or commercial software products that require a capable RDBMS.

# How We're Using PostgreSQL:
SQLAlchemy is a data-mapper that maps object relations to a database.

Models of data objects are first created. For example, creating a family class with family attributes. Once all the models are created, the config file helps map SQLAlchemy to the designated database. SQLAlchemy can use various databases such as SQlite, PostgreSQL, and Oracle. We designate the type of database we're using with the attribute: SQLALCHEMY_DATABASE_URI

We create our database in our db_create file. The db_create file links our database to our Flask app. Data is parsed from places like wikipedia. Then, data is added into database. After the database is created, queries can be made into the database. 
