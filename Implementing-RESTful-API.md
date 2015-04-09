**Documentation page:** https://flask-restless.readthedocs.org/en/latest/

**Why we're using Flask-Restless (from Flask-RESTless's documentation page):**

Flask-Restless provides a simple generation of ReSTful APIs for database models defined using SQLAlchemy (or Flask-SQLAlchemy). The generated APIs send and receive messages in JSON format.

**How to Use Flask-RESTless:**

REST allows us to make data requests: GET, PUT, POST, and DELETE using html.

Contrary to its name, Flask-RESTless is a RESTful API.

To check what's installed:
`pip list`

1. Download and install Flask-Restless
`pip install Flask-Restless`

2. Implement Flask-RESTless
* Import the APIManager from Flask-Restless
* Create the APIManager
* Create an API for each model and list what requests are needed such as GET

**Seeing the API results using the website:**
The general format for seeing an API is <website>/api/<model>
[Moon API](http://104.130.244.239/api/moon)

The general format for seeing a specific id of of a model is <website>/<api>/<model>/<model member id>
[Moon Member with ID = 1] (http://104.130.244.239/api/moon/1)

Going to another page if there's multiple pages: <website>/api/<model>?=page<page #>
[http://104.130.244.239/api/moon?=page2](http://104.130.244.239/api/moon?=page2)



---

Another option for RESTful APIs, similar to Flask-RESTless, is Flask-RESTful:

# Flask-RESTful
Documentation page: https://flask-restful.readthedocs.org/en/0.3.2/

**Why Use Flask-RESTFUL (from documentation page):**

Flask-RESTful is an extension for Flask that adds support for quickly building REST APIs. It is a lightweight abstraction that works with your existing ORM/libraries. Flask-RESTful encourages best practices with minimal setup. If you are familiar with Flask, Flask-RESTful should be easy to pick up.

Activate virtual environment
`. venv/bin/activate`

Install flask-restful using pip
`pip install flask-restful`

Dependencies:
python 