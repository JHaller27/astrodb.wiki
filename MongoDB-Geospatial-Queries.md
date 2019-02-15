_Official documentation for MongoDB Geospatial Queries: https://docs.mongodb.com/manual/geospatial-queries/_

## GeoJSON

Although geospatial data may be stored as "legacy coordinates", it is recommended that they are stored as GeoJSON objects:
```
<field>: { type: <GeoJSON type> , coordinates: <coordinates> }
```

**field**

This is simply the name of the GeoJSON object within a Document. While nothing more is required for Geospatial queries to work, the following query will improve the performance of future Geospatial queries that use this field:
```
db.collection.createIndex({ <field>: "2dsphere" })
```
`"2dsphere"` has a number of potential replacements, but this is the most useful value for us.

**type**

The `type` field must be one of a [few specified types](https://docs.mongodb.com/manual/reference/geojson/), but the two most potentially useful for this project are:
* `"Point"`
* `"MultiPoint"`

**coordinates**

All `<coordinates>` follow the format `[<longitude>, <latitude>]`.
* Valid longitude (LON) values are between -180 and 180, (both inclusive).
* Valid latitude (LAT) values are between -90 and 90 (both inclusive).

However, we are using RA/DEC coordinates, not LON/LAT.
* Valid right-ascension (RA) values are between 0 and 24, (both inclusive).
* Valid declination values are between -90 and 90 (both inclusive).

While the GeoJSON coordinates format (helpfully) follows the same order as RA/DEC coordinates and LAT coordinates are identical to DEC coordinate, RA coordinates must be converted to LON using - for example - the following (python) function:
```python
def hour2degree(ra):
    return (ra - 24) * 15 if ra > 12 else ra * 15
```
A similar function may be written to additionally (or optionally) accommodate minutes and seconds as well as hours.

## Querying

The [`$geoWithin`](https://docs.mongodb.com/manual/reference/operator/query/geoWithin/#op._S_geoWithin) operator will find all Documents (unordered) within an area.
The [`$centerSphere`](https://docs.mongodb.com/manual/reference/operator/query/centerSphere/#op._S_centerSphere) defines the shape of a sphere centered on a point with a radius given in **radians**.

Thus, we would use these together to create a query with the following format:
```
db.collection.find({ <field>:
    { $geoWithin:
        { $centerSphere: [ <center-coordinates>, <radians-radius> ] }
    }
})
```

The `<field>` here must match the `<field>` of a GeoJSON object.