[[API]]

When configured with aatree.core.lazy-opts, the [[Sorted Set]] created by the aatree.core.new-sorted-set function is an empty [AASet](https://github.com/laforge49/aatree/blob/master/src/aatree/AASet.clj) configured to support lazy deserializng and reserializing operations:
  - (aatree.core.byte-length lazy-set) - Returns the number of bytes needed to hold the serialized sorted set.
  - (aatree.core.put-bytebuffer lazy-sorted-set ByteBuffer) - Serializes the sorted set into the byte buffer. Nodes are serialized only when a node or parent node has been updated.
  - (aatree.core.load-lazy-sorted-set ByteBuffer) - Returns a lazy sorted set with internal references to the byte buffer. Deserialization will be performed lazily, as needed.
  - (aatree.core.load-lazy-sorted-set ByteBuffer opts) - Returns a lazy sorted set with internal references to the byte buffer. Deserialization will be performed lazily, as needed.

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/lazy_sorted_set_examples.clj)
```
(ns aatree.lazy-sorted-set-examples
  (:require [aatree.core :refer :all])
  (:import (java.nio ByteBuffer)))

(set! *warn-on-reflection* true)

(def opts (lazy-opts))

(def empty-set (new-sorted-set opts))
(println (byte-length empty-set)); -> 1

(def ls1 (conj empty-set :dog :cat :rabbit))
(println ls1); -> #{:cat :dog :rabbit}

(def ls1-len (byte-length ls1))
(println ls1-len); -> 85

(def ^ByteBuffer bb (ByteBuffer/allocate ls1-len))
(put-bytebuffer ls1 bb)
(.flip bb)
(def ls2 (load-lazy-set bb))
(println ls2); -> #{:cat :dog :rabbit}
```
