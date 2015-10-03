[[API]]

A lazy vectoor is an [[AAVector]] configured to support lazy desequencing and resequencing operations.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyLazyAAVector- An immutable empty lazy AAVector.
  - (create-lazy-aavector) - Returns emptyLazyAAVector.
  - (create-lazy-aavector [[opts|Options]]) - Returns an immutable empty lazy AAVector. (The opts map can be used to provide read-string options.)
  - (addn lazy-vector ndx val) - Returns a lazy vector with the additional value. (The count has been increased by 1.)
  - (dropn lazy-vector ndx) - Returns a lazy vector without the value at the given index. (The count has been decreased by 1.)
  - (lazy-byte-length lazy-vector) - Returns the number of bytes needed to hold the serialize vector.
  - (lazy-write lazy-vector ByteBuffer) - Serializes the vector into the byte buffer. Entries are serialized only when their serialized form has not been retained.
  - (load-aavector ByteBuffer) - Returns a lazy vector with an internal reference to the byte buffer. Deserialization will be performed lazily, as needed.