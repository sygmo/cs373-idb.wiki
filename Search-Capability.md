# Search Capability Requirements
Search allows our users to find specific data quickly. The more accurate our search is, the more helpful our search is to our users. Our search needed to meet several requirements. The requirements included:

* a list of links to the object model's (ex. planets, stars, ExoPlanets, constellations, moons)
* search results contextualized with the search terms showing up
* search results that are clickable
* multi-word searches that search for and results followed by or results

# The Complications of a Search Capability
Search can be hard to implement due to many factors. For example, a search needs to filter out unrelated information. One of the complications of the Search Capability is searching through our database and ensuring the correct results are returned.

# Creating Search with SQLAlchemy_Searchable
SQLAlchemy_Searchable searches an entire text for SQLAlchemy models. One of its limitations, however, is that SQLAlchemy_Searchable only supports PostgreSQL.