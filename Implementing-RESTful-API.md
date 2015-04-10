**Documentation page:** https://flask-restless.readthedocs.org/en/latest/

# Why We're Using Flask-Restless
Contrary to its name, Flask-Restless is a RESTful API for database models. Flask-Restless is defined and called using SQLAlchemy or Flask-SQLAlchemy. Flask-Restless is easy to setup, generates APIs, and sends data to the request in JSON format.

Most of our database's data can be publicly accessed through our API. Calling our API is done through HTTP GET requests to /api/model or /api/model/{id}. When we call GET, a JSON-formatted dictionary is returned to the caller so that the caller can parse the data from our PostgreSQL database and use it their application.

#How to Get Started Using Flask-Restless:

REST allows us to make data requests: GET, PUT, POST, and DELETE using html.

To check what's installed:
`pip list`

1. Download and install Flask-Restless
`pip install Flask-Restless`

2. Implement Flask-Restless
* Import the APIManager from Flask-Restless
* Create the APIManager
* Create an API for each model and list what requests are needed such as GET

# What Types of Calls Can Users Make?
## Allowing Only Get Calls
We decided to only use GET because we don't want users to be able to modify our database. Currently, users are able to get our six models: stars, constellations, families, planet, exoplanet, and moon. Users can use our API to get a list of any of the models or specific elements of the models (using the element's id). If users were able to do POST, PUT, or DELETE, users could modify our data in ways that weren't intended. Thus, only allowing for GET calls 

## Error Messages When Calls Don't Exist
Sometimes a user of our API may incorrectly call our API by calling a page that doesn't exist. When that occurs, the user will see an error message such as:

> Not Found

> The requested URL was not found on the server. If you entered the URL manually please check your spelling and try again.

In another case, the user could incorrectly call a model's id that doesn't exist. For example, maybe there are only 972 moons in our database. But the user calls moon with id 9889. As a result, the user will receive an empty set of brackets.
> {}

# Seeing the API Results Using the Website:
The general format for seeing an API is <website>/api/<model>

-star API: [http://104.130.244.239/api/star] (http://104.130.244.239/api/star)

-constellation API [http://104.130.244.239/api/constellation] (http://104.130.244.239/api/constellation)

-family API [http://104.130.244.239/api/family] (http://104.130.244.239/api/family)

-planet API [http://104.130.244.239/api/planet] (http://104.130.244.239/api/planet)

-ExoPlanet API [http://104.130.244.239/api/ExoPlanet] (http://104.130.244.239/api/ExoPlanet)

-moon API [http://104.130.244.239/api/moon](http://104.130.244.239/api/moon)

The general format for seeing a specific id of of a model is [website]/api/[model]/[model member id]

-moon with ID = 1 [http://104.130.244.239/api/moon/1] (http://104.130.244.239/api/moon/1)

Going to another page if there's multiple pages: [website]/api/[model]?=page[page #]

[http://104.130.244.239/api/moon?=page2](http://104.130.244.239/api/moon?=page2)



---

Another option for RESTful APIs, that we explored and is similar to Flask-Restless, is Flask-RESTful:

# Flask-RESTful
Documentation page: https://flask-restful.readthedocs.org/en/0.3.2/

**Why Use Flask-RESTFUL:**

Similar to Flask-Restless, Flask-Restful is an extension for Flask. Flask-Restless allows users to rapidly build REST APIs. Flask Restful runs with Object Relational Mappers such as SQLAlchemy. 

Activate virtual environment
`. venv/bin/activate`

Install flask-restful using pip
`pip install flask-restful`