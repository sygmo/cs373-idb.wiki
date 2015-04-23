## Data Model Relationships: 

We have six tables: family, constellation, star, exoplanet, planet, and moon (UML.pdf).
  
**Family:**  Family represents the eight named families of constellations.  Each family has a one to many relationship with the constellation table, meaning that one family contains one or many constellations.  We broke with the traditional classification schema in order to give our own Solar System a family of “Home”, which isn’t a family of constellations, but we wanted a special category for our own Solar System.
   
**Constellation:**  The constellation table represents the 88 named constellations - a group of stars forming a recognizable pattern that is traditionally named after its apparent form or identified with a mythological figure.  The fk_constellation_family column in the constellation table is a foreign key pointing to the id column in the family table.  It has a one to many relationship with the star table, meaning a constellation has one or more stars.  For our own Solar System, we will list its constellation as “Solar System” because it is not in a constellation.  Constellations are viewed from our perspective into the night sky here on Earth, so our sun is not a part of any, hence our special categorization.
 
**Star:**  The star table represents named stars in the galaxy. The number of stars is quite large, so we will limit the number of entries in this table only to stars with special significance. The fk_constellation_star column in the star table is a foreign key pointing to the id column in the constellation table.  The star table has a zero to many relationship with both the exoplanet table and also the planet table.
 
**Exoplanet:** The exoplanet table represents planets outside our Solar System.  The fk_star_planet column is a foreign key pointing to the id column in the star table.  

**Planet:**  The planet table represents planets in our Solar System.  The fk_star_planet column is a foreign key pointing to the id column in the star table.  The planet table has a zero to many relationship with the moon table.

**Moon:**  The moon table represents moons in our Solar System.  The fk_planet_moon column is a foreign key pointing to the id column in the planet table.  


## Data Model Attributes: 

**Family:**  Each family of constellations has an id and a name, representing the eight named families of constellations plus our Solar System, which we will represent as Home, in the family table. It also has a description. 

**Constellation:** Each constellation has several attributes, including id, name, stars with planets, meaning, history, fk_constellation_family, history, photo link, and photo. “Meaning” holds the definition of the constellation name while “history” gives a brief description of each constellation’s discovery and history since its creation, to the extent known. “Photo” holds a blob or bytea type in postgresql, which should be a jpg file. “Photo link” is a url to the photo.  Our own solar system will be listed under a row for Our Solar System, as it is not in a traditional constellation. All constellations excluding "Solar System" do not show an photo, photo_link, or history to allow more of the data we parsed from Wikipedia to be included on our website. We might go through and add photos and history later. 

**Star: ** Each star has an id, name, mass, radius, spectral_type, temperature, luminosity, stellar_distance, planetary systems, fk_constellation_star, history, photo link, and photo.  Most stars are currently classified under the Morgan–Keenan (MK) system using the letters O, B, A, F, G, K, and M, in a sequence from the hottest (O type) to the coolest (M type). Each letter class is then subdivided using a numeric digit with 0 being hottest and 9 being coolest.  The sequence has been expanded with classes for other stars and star-like objects that do not fit in the classical system, such as class D for white dwarfs and class C for carbon stars.
In the MK system a luminosity class is added to the spectral class using Roman numerals. This is based on the width of certain absorption lines in the star's spectrum which vary with the density of the atmosphere, distinguishing giant stars from dwarfs. Luminosity class 0 or Ia+ stars are hyper-giants, class I stars are supergiants, class II stars are bright giants, class III stars are regular giants, class IV stars are sub-giants, class V stars are main-sequence stars, class sd is used for sub-dwarfs, and class D is used for white dwarfs. All stars excluding "Sun" do not show an photo, photo_link, or history to allow more of the data we parsed from Wikipedia to be included on our website. We might go through and add photos and history later.

**Exoplanet:**  Each exoplanet has an id, name, when discovered, orbital period, semi-major axis, discovery method, history, fk_star_planet, photo link, and photo.  The semi-major axis is the radius of an orbit at the orbit’s two most distant points. All exoplanets do not show an photo, photo_link, or history to allow more of the data we parsed from Wikipedia to be included on our website. We might go through and add photos and history later.

**Planet:**   Each planet has an id, name, distance from the sun, orbital period, length of day, surface temperature, volume, mass, density, surface area, semi-major axis, number of rings, gravity, composition, atmosphere, number of moons, history, fk_star_planet, photo link, and photo. 
Moon:  Each moon has an id, name, radius, volume, mass, distance from planet, orbital period, surface gravity,  history, fk_planet_moon, photo link, and photo. 

**All Tables:** Each table has a TSVectorType to allow the user to search contextual attributes in the database. Each element must be a text attribute, otherwise there will be a compilation error. Every TEXT attibute other than photo or photo link is searchable.