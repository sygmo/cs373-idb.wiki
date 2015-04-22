# Search Capability Requirements
Search allows our users to find specific data quickly. The more accurate our search is, the more helpful our search is to our users. Our search needed to meet several requirements. The requirements included:

* a list of links to the object model's (ex. planets, stars, ExoPlanets, constellations, moons)
* search results contextualized with the search terms showing up
* search results that are clickable
* multi-word searches that search for and results followed by or results

# The Complications of a Search Capability
Search can be hard to implement due to many factors. For example, a search needs to filter out unrelated information. One of the complications of the Search Capability is searching through our database and ensuring the correct results are returned. Our database has multiple models. Thus, the search capability needs to search the correct model's table for the information. 

# Creating Search with SQLAlchemy_Searchable
SQLAlchemy_Searchable searches an entire text for SQLAlchemy models. One of its limitations, however, is that SQLAlchemy_Searchable only supports PostgreSQL.

1. Create a search page that will be served to users when users are searching
2. Take the search value that the user enters
3. Query each table of the database for the search value that the user enters. Add any further-filtering limits to the search as needed.
4. First, complete all the multi-word table searches with and
5. Then, complete all the multi-word table searches with or
6. Render the data into the search page and serve the returned results 