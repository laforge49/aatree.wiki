Here are the states for a disk block:

1. available
2. in-use
3. release-pending

The operations on this state are:

1. allocate some block. An available block is changed to in-use.
2. initiate-release. An in-use block is changed to release-pending.
3. complete-release. Zero or more blocks are changed from release-pending to available.

Available blocks are tracked using a bit-map. The maximum size of the database then size of the disk blocks * the number of bits in the bit-map. When a block is allocated, the corresponding bit in the bit-map is turned off. And when the release of a block is complete, the corresponding bit is set.

Release-pending blocks are tracked in a sorted map, keyed by timestamp. This allows them to be aged before being made available--so that any long-running queries active at the time their release was initiated will have been completed. the assumption then is that there will be a time-limit on long-running queries.

The disk management functions will be implemented as closures accessible via thread-bound references which remain bound only while a transaction update is being bound. Access to these functions then is limited to the thread which is performing the update operation.
