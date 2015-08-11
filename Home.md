Welcome to the **arkimet** project.

The software is regularly used by [Hydrometeorological service of ARPA Emilia Romagna](http://www.arpa.emr.it/sim) for archiving and managing meteorological data (WMO GRIB, WMO BUFR, HDF5)

----
# Introduction

Arkimet is a set of tools to organize, archive and distribute data files. It currently supports data in GRIB, BUFR, HDF5 and VM2 formats.
Arkimet manages a set of datasets, each of which contains omogeneous data. It exploits the commonalities between the data in a dataset to implement a fast, powerful and space-efficient indexing system.
When data is ingested into arkimet, it is scanned and annotated with metadata, such as reference time and product information, then it is dispatched to one of the datasets configured in the system.
Datasets can be queried with a comprehensive query language, both locally and over the network using an HTTP-based protocol.
Old data can be archived using an automatic maintenance procedure, and archives can be taken offline and back online at will. A summary of offline data is kept online, so that arkimet is able to report that more data for a query would be available but is currently offline.

----

See also:

[[Features|Features]]

[[Factsheet|Factsheet]]
