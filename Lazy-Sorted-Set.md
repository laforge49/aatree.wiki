(New in 0.3.3.)

[[API]]

A lazy set is an [[AASet]] configured to support lazy deserializing and reserealizing operations.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyLazyAASet - An immutable empty lazy AASet.
  - (create-lazy-aaset) - Returns emptyLazyAASet.
  - (create-lazy-aaset [[opts|Options]]) - Returns an immutable empty AASet. The opts map may contain a comparator to control the order of the entries as well as read-string options.
  - (lazy-byte-length lazy-set) - Returns the number of bytes needed to hold the serialized set.
  - (lazy-write lazy-set ByteBuffer) - Serializes the set into the byte buffer. Entries are serialized only when their serialized form has not been retained.
  - (load-aaset ByteBuffer) - Returns a lazy set with an internal reference to the byte buffer. Deserialization will be performed lazily, as needed.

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
