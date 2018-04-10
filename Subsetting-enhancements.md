## Proposal for subsetting enhancements to arkimet datasets

There is a demanding need to perform customized subsetting of gridded datasets
(either extracting a rectangular subarea, or a list of sparse points) at query time
without decoding the full message with grib_api (a kind of big-data approach).

This is a proposal on how this could be implemented in arkimet. In order for this to be possible the dataset should at least respect the following conventions:

 * Ni, Nj fixed (do not necessarily check on the full area, trust the user)
 * only simple packing allowed for data section, no compression, no bitmap
 * if possible do not require a fixed the number of bits per value and allow constant fields to be coded with 0 bits

additionally, if a dataset is declared to be "subsettable", arki-scan should index for each message the offset to start of data values (offset of `values` key for grib1, `codedValues` for grib2), and add metadata for the `bitsPerValue` key; should we consider to add metadata also for `binaryScaleFactor`, `referenceValue`, `bitsPerValue` and decimalScaleFactor for grib2? Probably not.

The process of data retrieval and subsetting could be done following this scheme:
 * a pre-plugin should interpret the subset query key and pass to arkimet the desired subset of points in the form of a list of points or point intervals or a compact notation defining a rectangular subset
 * arki-server/arki-query, for each message returned, should cut out from the values buffer only the required values (without using grib_api, just copy bits from memory buffer) and... horror... give back a fake grib message containing only the bits corresponding to the requested points to a post-plugin
 * in case of a rectangular area the post-plugin could reconstruct a clean grib message possibly avoiding also the use of grib_api for efficiency, dangeorous operation, it has to rewrite in place the grid description section, fortunately in the same way for every message
 * if the request is for a list of sparse points what can we do?

Does it make sense at all?
