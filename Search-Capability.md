# Search Capability Requirements
Search allows our users to find specific data quickly. The more accurate our search is, the more helpful our search is to our users. Our search needed to meet several requirements. The requirements included:

* a list of links to the object model's (ex. planets, stars, ExoPlanets, constellations, moons)
* search results contextualized with the search terms highlighted
* search results that are clickable
* multi-word searches that search for "and" results followed by "or" results

# The Complications of a Search Capability
Search can be hard to implement due to many factors. For example, a search needs to filter out unrelated information. One of the complications of the search capability is searching through our database and ensuring the correct results are returned. Our database has multiple models, so the search capability needs to search the correct model's table for the information. 

# Creating Search with SQLAlchemy_Searchable
SQLAlchemy_Searchable searches an entire text for SQLAlchemy models. One of its limitations, however, is that SQLAlchemy_Searchable only supports PostgreSQL. Since we decided long ago to use PostgreSQL, this made using Searchable an easy decision. The following steps explain our search process:

1. Add the following line to each model as a column: search_vector = db.Column(TSVectorType('name', 'history'))
This allows the database to store words that the user will search on. It automatically removes common words such as: the, this, a, etc.
2. In the db_create.py file, add the following line before any other lines involving creating or deleting the tables: db.configure_mappers()
This allows the tsvectors to be adding dynamically to the database.
3. In script.js, we added a function that gets the query parameter using ajax that the user has searched. The query parameter is "val".
4. In __init__.py, create a function "searchPage" that will serve the results from the search to our template (search.html). First, it get the query parameter (searchVal) and removes any - that are in between words to make the search better. It leave one that has " -" to allow the user to negate searches.
5. Next, searchPage will remove and " and " or " or " between words because SQLAlchemy_searchable uses these words to do the and and or searches. Nothing between words is and search by default.
6. Next, we query each model (example: query_family = db.session.query(family)) to get all of the results for that model. Then we filter by searchVal using SQLAlchemy_searchable (example: and_query_family = search(query_family, searchVal)) to get the results that only match the search.
7. We repeat 6 by adding or's in between each word before searching.
8. We pass the results from each search query to the template, and then display the page like we normally would.
9. To add highlighting, we added a script tag with a function at the bottom of search.html. When it was added to script.js, it would throw an error, and we only needed the function in search.html. It is called once the document is ready. It changes searchVal to all lowercase, and loops through each word. Then, it loops through all elements with the class search_result in the html file. It then adds a span class highlight to each matching word. Since the span tags were added during multiword search, we had to use a temporary variable for the innerHTML element (in all lower case) and replace each span tag with spaces since spaces are never included in search.
10. Our highlight will also highlight words that are excluded from the search (example: the), but they do not filter to any results during the search. Since the user searched those words though, we figured we should still leave them highlighted.

# Things to Consider When Creating a Search
As a developer, one must keep in mind the best way to present the data to the user. For example, would search results look best as a list of tables? Where do we place the search bar? How many results from a search should be returned? Should there be titles listing what the search was and how the results are displayed?

For our project, the data is loaded into a table-like format, sorted by the whether the search contained an "and" or an "or" keyword. Additionally, our project sorts the data by which model (ex. star, planet, constellations, exoplanets, and moons) the result came from. 

From our model, we decided that every name should be searchable, so every table in model has name as an attribute in the TSVector. We also search on the history/description for each table. Constellation has a meaning column, stars had a Spectral Type column, and exoplanets had discovered and discovery method. Since all of these attributes have a context, we also added them to the TSVector for the respective tables. Any words in these columns (excluding the words such as the, this, a, etc.) are added.
