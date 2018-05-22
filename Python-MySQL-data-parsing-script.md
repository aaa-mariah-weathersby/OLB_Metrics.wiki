### Process mainframe dropfile script

The python script `processfile.py` located at [BE/parser](https://github.com/aaa-mariah-weathersby/OLB_Metrics/tree/parser_v2/BE/parser) does the following:

1. Open and read contents of binary file `transfertest79.txt`
1. Split the contents on the `\r\n` character to iterate over each record
1. Process each row to extract out the `CACHED_DATA` column as a quote
   1. Split by data column separator `\x00\x00`
   1. Remove 2 binary characters
   1. Remove `\x00\x00` padding
1. Write quote data to `DATA.txt`

This script requires:
* json, re - from python standard library
* unittest - module for unit testing
* pylint - module for linting

In the directory where the source binary file `transfertest79.txt` is located, run the following:

```
python processfile.py
```

> NOTE: must currently be run in same directory where `transfertest79.txt` is located.

#### Testing

Unit tests (via `unittest` module) and pylint by running:

```
python processfile_unittest.py
```

### Inject formatted data into MySQL DB
1. in `transform-data.py` update the `RAW` variable to the path where exported data (newly formatted) will be placed
1. Run `python transform-data.py` from root library
> NOTE: must currently be run on host machine for MySQL DB (connection is currently configured for localhost only)
