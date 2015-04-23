# What is Apiary?
Apiary helps document API design (an API mockup) and allows team members to contribute to the shared API editor (Figure 3). Apiary can connect with GitHub, so that when team members press “Save and Publish”, the API BluePrint gets saved onto GitHub and allows version control.
 
Figure 3: API editor
The API design teaches the user about the attributes of our tables, what format and information users will get with an HTTP GET request, and try the call requests on a Mocker Server. The requests return dictionaries that are formatted in JSON and can be parsed by the user for information.
Our API has resources for our pages: constellations, exoplanets, family, moon, planet, and star. Using our API, users can get a list of those resource objects or a single resource object. 

**Dependencies**

decorator==3.4.2

Flask==0.10.1

Flask-Restless==0.17.0

Flask-SQLAlchemy==2.0

itsdangerous==0.24

Jinja2==2.7.3

MarkupSafe==0.23

mimerender==0.5.5

psycopg2==2.6

pyparsing==2.0.3

python-dateutil==2.4.2

python-mimeparse==0.1.4

screenutils==0.0.1.5.4

six==1.9.0

SQLAlchemy==1.0.0

SQLAlchemy-Searchable==0.9.2

SQLAlchemy-Utils==0.30.0

validators==0.7

Werkzeug==0.10.4
 
The database behind the application is running on Postgresql and being managed by SQLAlchemy’s ORM. SQLAlchemy is defining and providing the data models, which are described in more detail on the data model’s relationships section. Psycop2 is the driver required for SQLAlchemy to work with the Postgres database. 