## How to run scripts

After completing installation, there are a few ways to run python scripts:
1. If using a venv, make sure you've first activated the venv with `astrodb$ . activate`, then use...
   * `astrodb/src$ ./<filename>.py` or...
   * `astrodb/src$ python <filename>.py`.
   * (Deactivate the venv either with `$ deactivate` or simply by closing the terminal)
1. If not using a venv, use...
   * `astrodb/src$ python3.7 <filename>.py`

## Specific files

### `mass_add_mongo.py`

At present, the only script available (`mass_add_mongo.py`) reads a fits file
(via [AstroPy](http://www.astropy.org/astropy-tutorials/FITS-tables.html))
and dumps all records in the file's table to a MongoDB server (via [PyMongo](https://api.mongodb.com/python/current/)).

For more detailed information, run `astrodb$ python mass_add_mongo.py -h`.