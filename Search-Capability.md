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

1. Create a search page displaying search results that will be served to users
2. Take the search value that the user enters
3. Query each table of the database for the search value that the user enters. Add any additional filtering limits to the search as needed.
4. First, complete all the multi-word table searches with "and"
5. Then, complete all the multi-word table searches with "or"
6. Render the data into the search page and serve the returned results 

# Things to Consider When Creating a Search
As a developer, one must keep in mind the best way to present the data to the user. For example, would search results look best as a list of tables? Where do we place the search bar? How many results from a search should be returned? Should there be titles listing what the search was and how the results are displayed?

For our project, the data is loaded into a table-like format, sorted by the whether the search contained an "and" or an "or" keyword. Additionally, our project sorts the data by which model (ex. star, planet, constellations, exoplanets, and moons) the result came from. 
