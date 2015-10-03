[[API]]

A lazy map is an [[AAMap]] configured to support lazy desequencing and resequencing operations.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyLazyAAMap - An immutable empty lazy AAMap.
  - (create-lazy-aamap) - Returns emptyLazyAAMap.
  - (create-lazy-aamap [[opts|Options]]) - Returns an immutable empty AAMap. The opts map may contain a comparator to control the order of the entries as well as read-string options.
  - (lazy-byte-length lazy-map) - Returns the number of bytes needed to hold the serialized map.
  - (lazy-write lazy-map ByteBuffer) - Serializes the map into the byte buffer. Entries are serialized only when their serialized form has not been retained.
  - (load-aamap ByteBuffer) - Returns a lazy map with an internal reference to the byte buffer. Deserialization will be performed lazily, as needed.
