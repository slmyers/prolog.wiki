The `log` package is composed of

* config
* index
* segment
* store

# config
Holds size constraints and initial values for `segment`.

# index
The index maps records to their offset of position in the store file.

# store
The store manages storage of the actual records

# segment
Segment is a subsection of the entire log, there is an index paired to a store.

# log
A log has multiple segments and is responsible for retrieving from and appending to the appropriate segment.