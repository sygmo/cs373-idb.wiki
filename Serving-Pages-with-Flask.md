Flask is managed by uWSGI.  uWSGI talks to nginx, and nginx handles contact with the outside world. When a client connects to the server trying to reach our Flask app:
* nginx opens the connection and proxies it to uWSGI
* uWSGI handles the Flask instances we have and connects one to the client
* Flask talks to the client

We have a nginx configuration file, nginx.conf that works with uwsgi on port 4242. The communication between nginx and uWSGI is done via a socket file, called universe_uwgi.sock.  We create this with our uWSGI configuration file, universe_uwsgi.ini.  We execute uWSGI and pass it the newly created configuration file with the uwsgi --ini universe_uwsgi.ini command.  Now nginx can connect to the uWSGI process.

Right now, all of the pages are static for the web application.  We include the following in the __init__.py file to allow the project to work:
                `from flask import Flask, render_template, url_for, g, request, session, redirect, abort, flash`
                `app = Flask(__name__)`
                    `if __name__ == "__main__":`
                    `app.run(host='0.0.0.0', port=8080)  `                                                                                                                                                     

We are running the application using nginx and uwsgi right now, but if we just wanted to run the python file __init__.py, the above app.run line would be necessary. We have port 8080 open if we wanted to do this.  

These allow Flask to work with our application and run. To render each page, there must be a separate function for each template page. The following examples is the standard format for serving a page through flask.

For our static functions, we serve a page like this:
`@app.route(‘/example’)`
`def examplepage():`
    `return render_template("example.html")` 

For our dynamic functions, we serve pages like this:
`@app.route('/exoplanets')`
`def exoplanetspage():`
    `query = db.session.query(exoplanet, star, constellation, family).filter(exoplanet.fk_star_planet == star.id)\`
                                                `.filter(star.fk_constellation_star == constellation.id)\`
                                                `.filter(constellation.fk_constellation_family == family.id).all()`

    `return render_template("exoplanets.html", exoplanets = query)`



All html files are templates and are stored in the /templates directory. Flask is also used in these html files.
Right now we are using it for the following cases:
* The ability to insert our navbar in each template, to display variable returned through the query, for loops to display a whole query, insert static files into the page, and if/else statements to display images and history if the object is within the home family.
    
Example for how to include the navbar:
            `{% include 'navbar.html' %} `
This is included at the top of each body element in each page. It will include html from another file relative to the location in the file.

Example of if statement:
`{% if moons > 0 %}`
	`{% for x in all_moons %}`
		`<div class="col-lg-4 col-sm-6 text-center offset 0">`
		    `<img class="img-responsive img-center" src="../static/{{ x[0].photo }}" alt="{{ x[0].name }}">`
		    `<h3><a href="/moons/{{ x[0].name }}">{{ x[0].name }}</a></h3>`
		`</div>`
	`{% endfor %}`
`{% endif %}`

Example of for loop:
`{% for x in all_moons %}`
	`<div class="col-lg-4 col-sm-6 text-center offset 0">`
		`<img class="img-responsive img-center" src="../static/{{ x[0].photo }}" alt="{{ x[0].name }}">`
		`<h3><a href="/constellations/{{ x[0].name }}">{{ x[0].name }}</a></h3>`
	`</div>`
`{% endfor %}`

Example of displaying variable from query:
    <td>{{temperature}} K</td> <!-- displays a variable called temperature in a table -->

* Inserting files into the html.
    Examples:
            `{{ url_for('static', filename='css/bootstrap.min.css') }}`
            `{{ url_for('static', filename='js/jquery-2.1.3.min.js') }}`
The first parameter ‘static’ is the folder relative to the root where the content is stored, which is static for this project. Filename is the relative path to a file with the data in the static folder. Flask will use this file as the source of the data.