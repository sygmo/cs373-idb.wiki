# What is Apiary?
Apiary helps document API design (an API mockup) and allows team members to contribute to the shared API editor. Apiary can connect with GitHub, so that when team members press “Save and Publish”, the API BluePrint gets saved onto GitHub and allows version control.
 
# API editor
The API design teaches the user about the attributes of our tables, what format and information users will get with an HTTP GET request, and try the call requests on a Mock Server. The requests return dictionaries that are formatted in JSON and can be parsed by the user for information.
Our API has resources for our pages: constellations, exoplanets, family, moon, planet, and star. Using our API, users can get a list of those resource objects or a single resource object. 

# How Apiary Relates to our Database 
Apiary relies on our database to implement the required calls. Apiary lists what the required calls are and how they can be accessed by API users.

The database behind the application is running on PostgreSQL and being managed by SQLAlchemy’s ORM. SQLAlchemy is defining and providing the data models, which are described in more detail on the data model’s relationships section. Psycop2 is the driver required for SQLAlchemy to work with the Postgres database. 
