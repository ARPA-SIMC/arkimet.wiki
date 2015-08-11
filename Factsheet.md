# Factsheet #

The metadata currently supported are:

* Reference time
* Origin
* Product
* Level
* Time Range
* Area
* Ensemble run information

The formats used to handle metadata are:

* Arkimet-specific compact binary representation
* Human-readable, easy to parse [YAML](http://www.yaml.org/) representation
* [JSON](http://www.json.org/)

The file formats that can be scanned are:

* WMO GRIB (edition 1 and edition 2), any template can be supported via [grib_api](https://software.ecmwf.int/wiki/display/GRIB/Home) and [LUA](http://www.lua.org/) scripts.
* WMO BUFR (edition 3 and edition 4), via [DB-All.e](https://github.com/ARPA-SIMC/dballe)
* HDF5, currently only used for ODIM radar data.
* VM2 ascii line-based format used by [ARPA SIMC](http://www.arpa.emr.it/sim).
* The software architecture is mostly format-agnostic, and is built to support implementing more data formats easily.

The query language supports:

* Exact or partial match on any types of metadata
* Advanced matching of reference times:
```
    # Open or close intervals
    reftime:>=2005
    reftime:>=2005,<2014
    # Exact years, month, days, hours, etc.
    reftime:=2007
    reftime:=2012-05
    # Time extremes can vary in precision
    reftime:>=2005-06-01 12:00
    # Also interval of time of day can be specified
    reftime:>=12:00,<18:00
    # And repetitions during the day
    reftime:>=2007-06/6h
    reftime:=2007,>=12:00/30m,<18:00
```
* Geospatial queries
```
   area: bbox covers POINT(11 44)
   area: bbox intersects LINESTRING(10 43, 10 45, 12 45, 12 43, 10 43)
```
* It is possible to configure aliases for query fragments, to use in common-queries:
```
   area: italy
```

**Licensing and acquisition**

 * Arkimet is Free Software, licensed under the GNU General Public License version 2 or later. 
 * Arkimet should build and run on any reasonably recent Unix system, and has been tested on Debian, RedHat, Suse Linux and AIX systems.
 * [LUA](http://www.lua.org/) version 5.0 or later is required for the import scripts.
 * [SQLite](http://www.sqlite.org/) is required for indexed datasets  and an embedded version is included with arkimet and used if the system does not provide one.
 * The fast LZO compression library is required for saving space-efficient metadata, and an embedded version is included with arkimet and used if the system does not provide one.
 * [CURL](http://curl.haxx.se/) is optionally required to access remote datasets.
 * [ECMWF grib api](https://software.ecmwf.int/wiki/display/GRIB/Home) is optionally required for GRIB (edition 1 and 2) support
 * [DB-All.e](https://github.com/ARPA-SIMC/dballe) version 6.0 or later and [wreport](https://github.com/ARPA-SIMC/wreport) are optionally required to enable BUFR support.