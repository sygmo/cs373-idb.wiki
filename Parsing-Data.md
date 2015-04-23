# Parsing Data
Data is one of the most important parts of any website and feature. Data gives meaning and context to the technical tool and is very valuable to the user. One of the problems many projects face is collecting the data they need and serving it to their user in a clear, helpful, and useful way.

Manually entering data can be time consuming and prone to errors.

Instead, developers can parse data. Our project parses data using JSoup.

# JSoup Is Helpful For Parsing
Jsoup is an HTML parser that can powerfully manipulate and extract data using DOM, CSS, URL, and jquery. When JSoup finds the elements on the page with the data, the developer can start parsing. Through jsoup, the developer can decide what HTML to input and extract the data in a useful format to be customized to fit their project's needs.

For example, our project returns more than 188 exoplanets, 183 stars, and 90 constellations. To research each of those exoplanet, star, and constellation objects and manually enter the data would be extremely time consuming. Instead, parsing the wikipedia pages for the needed information on these objects helps provide a fast and scalable way to get the needed data.

In our db_create file ([https://raw.githubusercontent.com/sygmo/cs373-idb/master/db_create.py](https://raw.githubusercontent.com/sygmo/cs373-idb/master/db_create.py)), the objects being added to the database gained their information from jsoup. Thus, each database objects can be created quickly and accurately.
 
# How to Use JSoup
Jsoup documentation: [http://jsoup.org/](http://jsoup.org/)

1. Add jsoup's dependency information into pom.xml file for the project
2. Import jsoup with its node documents, node elements, and select elements
3. Parse the selected websites and use Standard Out to output the information to a separate folder (ex. https://github.com/sygmo/cs373-idb/blob/4ed883f8d184a3672635725082ea2efe8791b07c/ParseData/src/Driver.java)

JSoup parses by first getting a connection to the webpage that is going to be parsed. Then we can get the elements by getting the elements by class. We loop through those Elements and use regexes to get the data that we need. The pattern differs by the information that we want to get. We decided to parse the information in MSun instead of by kg, km, km^3 because some of the numbers were 10^23, and we were worried that maybe some of the numbers could have a chance of overflow. Also, the script was not perfect. We did not use it to get information on moons, and a few of the outputs were invalid. We went through and fixed those issues by hand.
