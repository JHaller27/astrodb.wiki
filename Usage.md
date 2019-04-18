## How to run scripts

After completing [installation](./Installation), there are a few ways to run python scripts:
1. If using a venv, make sure you've first activated the venv with `astrodb$ . activate`, then use...
   * `astrodb/src$ ./<filename>.py <args>` or...
   * `astrodb/src$ python <filename>.py <args>`.
   * (Deactivate the venv either with `$ deactivate` or simply by closing the terminal)
1. If not using a venv, use...
   * `astrodb/src$ python3.7 <filename>.py <args>`

## Specific files

### `mass_add_mongo.py`

Reads a data source file
(e.g. via [AstroPy](http://www.astropy.org/astropy-tutorials/FITS-tables.html) if a `.fits` file)
and dumps all records in the file's table to a MongoDB server (via [PyMongo](https://api.mongodb.com/python/current/)).

#### Command-line arguments

_Note: Can be displayed in a terminal with the `-h` or `--help` arguments._

<div class="argtab" style="color: red">

| Argument            | Description | Example |
|:--------------------|:------------|:--------|
| `source_path` | (required) Path to source data file | `~/Downloads/cos_merged_v1.1.fits` |
| `-d, --db <text>` | (required) Name of the database where the data will be stored. If it does not exist, it will be created! Make sure you're following the [naming restrictions](https://docs.mongodb.com/manual/reference/limits/#restrictions-on-db-names). | `--db astrodb` or <br> `-d MySuperCoolDatabase` |
| `-c, --coll <text>` | (required) Name of the collection in the database where the data will be stored (if it does not exist, it will be created!) Make sure you're following the [naming restrictions](https://docs.mongodb.com/manual/reference/limits/#restrictions-on-db-names). | `--coll maunakea-2019` or <br> `-d Stars` |
| `-u, --uri <text>` | Address of the database (defaults to `localhost`: a local MongoDB instance) | `--uri mongodb+srv://jsmith:<password>@astrodb-abc12.azure.mongodb.net/test` or <br> `-u mongodb://localhost:27017/` |
| `--src <text> ` | Use this to override the source name used in the actual records. If not specified, will default to the name of the file from `source_path` (ignoring everything before the last separator, usually a slash or backslash). | `--src "hubble-2019"` or <br> `--src "RIT-observatory-2185"` |
| `-b, --buffer <integer>` | Number of records that will be stored in memory before they are uploaded to the database (defaults to 1). See [here](./Buffer-Size) for notes on what to choose. | `--buffer 1` or <br> `-b 1000` |
| `-s, --sep <float>` | The maximum separation (in arc seconds) required for two objects to be merged (defaults to 0.0). Objects whose coordinates are below this threshold will be considered the same object and will be stored in the same Document. | `--sep 10` or `-s 5.243157` |
| `-f, --format <text>` | Format of the source file (defaults to "fits"). Must be "fits" or one of the [supported ascii file types](http://docs.astropy.org/en/stable/io/ascii/index.html#supported-formats). | `--format fits` or <br> `-f sextractor` |
| `--delim <text>` | Delimiter used when parsing an ascii file. If not specified, will use the default delimiter for the specified format type. | `--delim " "` for spaces, or <br> `--delim "\t"` for tabs |
| `--coords "<RA>, <DEC>"` | Names of the fields containing the RA and DEC fields in the source file (defaults to "RA, DEC"). | `--coords "ra, dec"` or <br> `--coords "hRA, hDEC"` |

</div>