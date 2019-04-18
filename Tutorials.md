## MongoDB Document Format

Documents in an AstroDB Document are formatted as...

```
coords:
  ra:
    min: <min ra in this Document>
    max: <max ra in this Document>
  dec:
    min: <min dec in this Document>
    max: <max dec in this Document>
data:
  [
  0:
    source: <source file tag>,
    <field1>: <field1-data>,
    <field2>: <field2-data>,
    ...
    <fieldN>: <fieldN-data>

  1:
    source: <source file tag>,
    <field1>: <field1-data>,
    <field2>: <field2-data>,
    ...
    <fieldN>: <fieldN-data>
  ]
```

The **coords** field provides an easy way to access the minimum/maximum coordinates for a Document, since a Document might contain the coordinates for many objects.

The **data** field is a list of object records, imported directly from the source file.

The **source** field is the name (or nickname) of the original file for that object record.

## Tutorials

### AstroPy Tutorials

AstroPy tutorials can be found [here](http://www.astropy.org/astropy-tutorials/FITS-tables.html).

For coordinate matching information, see [AstroPy coordinate tutorial](http://docs.astropy.org/en/stable/coordinates/).

### PyMongo Tutorials

[w3schools tutorial](https://www.w3schools.com/python/python_mongodb_getstarted.asp): great for beginners and for experts, and as a step-by-step tutorial and as a quick reference.

### (deprecated/not in use) MongoDB Geospatial Queries

MongoDB's built-in [Geospatial Queries](https://docs.mongodb.com/manual/geospatial-queries/) allow querying for records based on longitude/latitude coordinates.
* See the [MongoDB Geospatial Queries page](https://github.com/JHaller27/astrodb/wiki/MongoDB-Geospatial-Queries) on this wiki for more information
* See MongoDB's [Find Restaurants with Geospatial Queries](https://docs.mongodb.com/manual/tutorial/geospatial-tutorial/) for an additional tutorial