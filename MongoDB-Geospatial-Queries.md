_Official documentation for MongoDB Geospatial Queries: https://docs.mongodb.com/manual/geospatial-queries/_

## GeoJSON

Although geospatial data may be stored as "legacy coordinates", it is recommended that they are stored as GeoJSON objects:
```
<field>: { type: <GeoJSON type> , coordinates: <coordinates> }
```

The `type` field must be one of a [few specified types](https://docs.mongodb.com/manual/reference/geojson/), but the `"Point"` type is most likely to be useful for us (as well as possibly the `"MultiPoint"` type).