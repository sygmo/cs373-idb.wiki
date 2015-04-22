# Parsing Data
Data is one of the most important parts of any website and feature. Data gives meaning and context to the technical tool and is very valuable to the user. One of the problems many projects face is collecting the data they need and serving it to their user in a clear, helpful, and useful way.

Manually entering data can be time consuming and prone to errors.

Instead, developers can parse data. Our project parses data using Selenium and jsoup.

# Why Selenium and jsoup Are Helpful For Parsing
Selenium automates web applications and can be used to browser automation, scripts, and testing. Jsoup is an HTML parser that can powerfully manipulate and extract data using DOM, CSS, URL, and jquery. When Selenium is combined with jsoup, the developer can start parsing. Through jsoup, the developer can decide what HTML to input and extract the data in a useful format to be customized to fit their project's needs.

For example, our project returns more than 188 exoplanets, 183 stars, and 90 constellations. To research each of those exoplanet, star, and constellation objects and manually enter the data would be extremely time consuming. Instead, parsing the wikipedia pages for the needed information on these objects helps provide a fast and scalable way to get the needed data.

In our db_create file ([https://raw.githubusercontent.com/sygmo/cs373-idb/master/db_create.py](https://raw.githubusercontent.com/sygmo/cs373-idb/master/db_create.py)), the objects being added to the database gained their information from jsoup. Thus, each database objects can be created quickly and accurately.
 
# How to Use Selenium and jsoup
Jsoup documentation: [http://jsoup.org/](http://jsoup.org/)

Selenium documentation: [http://www.seleniumhq.org/](http://www.seleniumhq.org/)

1. Add jsoup's and selenium into pom.xml file to the project
2. Import jsoup with its node documents, node elements, and select elements
3. Parse the selected websites and extract the data as json (ex. https://github.com/sygmo/cs373-idb/blob/4ed883f8d184a3672635725082ea2efe8791b07c/ParseData/src/Driver.java)
