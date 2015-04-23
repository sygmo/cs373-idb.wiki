# What are Unit Tests
Unit tests test specific components of our database to make sure our program is running as we expect it to behave.

# How We Used Unit Tests To Test Our Database
Before the tests are run, the setUp() function creates a new Sqlite database and fills it with the tables inside our SQLAlchemy data model, which is contained inside models.py. Sqlite is used instead of Postgres to allow the tests run from any machine without any restrictions of connection. This is due to the fact that Postgres requires a connection in order to be accessed unlike Sqlite, which creates a single local file with the data and can be easily accessed. A lock is also created to prevent any concurrency problems within the test cases.
The unit tests handle four different types of cases within the data model and SQLAlchemy ORM system:

1. The first case type tests our ability to write information to the database. Using SQLAlchemy we insert a new entry to the table and check the quantity of rows in the table to make sure it was added.
2. The second case type tests our ability to read data from the database. This test inserts a new row with a specific name that we then pull in order to check that it exists.
3.     The third case type tests our ability to delete specific rows from the database. To test this we insert a new row into the desired table, then assert that the data has been inserted. The row is then queried through SQLAlchemy and deleted. At the end we assert that the data does not exist in the database anymore.
4.     The last case type tests our ability to query other data and data types from the tables. For this case we insert a row with more than one single variable and data type and assert that we are obtaining the same data we submitted and in the same format.

These four case types are run over all our tables to test if they are being built and accessed correctly.

# In What Situations Did We Use Unit Tests 
Unit tests were created for checking the different models (models.py), PostgreSQL database (to make sure things were correctly being added/deleted/modified), our search, and our API (how requests and APIs are made).
