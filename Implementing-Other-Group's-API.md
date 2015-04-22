# What are APIs?
An API is an Application Programming Interface. An API teaches developers how to interact with software components - such as what calls can be made, where to make the calls, and what data will be returned from the call.

# Understanding swe_t.py's API
Apiary helped the various groups document the API. Our group was responsible for implementing swe_t.py's API:
[http://docs.celebrityrapsheet.apiary.io/#](http://docs.celebrityrapsheet.apiary.io/#)

Swe_t.py named their API documentation as celebrity rap sheet (CRS). 

CRS allowed us to call 3 main different models/collections: celebrity, crime, and charges. For each of these models/collections, we can get a list of the objects in the models/collections or get specific model/collection objects. Once we call the models/collections, the site's data is returned as a json. Then, specific data attributes from the json can be called and implemented as needed.

# Implementing swe_t.py's API
1.  Create a file, such as getJson: [https://github.com/sygmo/cs373-idb/blob/9c391ba3a4761076b4a59f289db1a3efa2ff30c4/getJson.py](https://github.com/sygmo/cs373-idb/blob/9c391ba3a4761076b4a59f289db1a3efa2ff30c4/getJson.py)
, that states which URLs to get the JSON objects from. In particular, the urlib.request function is called so that the JSON is extracted correctly.

2. Get the needed data from other parts of swe_t.py's API, using getJson

3. Send the JSON Object [https://github.com/sygmo/cs373-idb/blob/9c391ba3a4761076b4a59f289db1a3efa2ff30c4/__init__.py](https://github.com/sygmo/cs373-idb/blob/9c391ba3a4761076b4a59f289db1a3efa2ff30c4/__init__.py) 
to the Flask app route so that Flask can render the template with the JSON Object

4. Tell the HTML file how you want to display the JSON object and its attributes [https://github.com/sygmo/cs373-idb/blob/9c391ba3a4761076b4a59f289db1a3efa2ff30c4/templates/darksideapi.html](https://github.com/sygmo/cs373-idb/blob/9c391ba3a4761076b4a59f289db1a3efa2ff30c4/templates/darksideapi.html)
