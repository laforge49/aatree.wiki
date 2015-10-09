[[API]]

A lazy map is an [[AAMap]] configured to support lazy desequencing and resequencing operations.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyLazyAAMap - An immutable empty lazy AAMap.
  - (create-lazy-aamap) - Returns emptyLazyAAMap.
  - (create-lazy-aamap [[opts|Options]]) - Returns an immutable empty AAMap. The opts map may contain a comparator to control the order of the entries as well as read-string options.
  - (lazy-byte-length lazy-map) - Returns the number of bytes needed to hold the serialized map.
  - (lazy-write lazy-map ByteBuffer) - Serializes the map into the byte buffer. Entries are serialized only when their serialized form has not been retained.
  - (load-aamap ByteBuffer) - Returns a lazy map with an internal reference to the byte buffer. Deserialization will be performed lazily, as needed.

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/lazy_map_examples.clj)
```
(ns aatree.lazy-map-examples
  (:require [aatree.core :refer :all])
  (:import (java.nio ByteBuffer)))

(set! *warn-on-reflection* true)

(println (lazy-byte-length emptyLazyAAMap)); -> 1

(def lm1 (conj emptyLazyAAMap {:dog "Jack" :cat "Sammy" :rabbit "Henry"}))
(println lm1); -> {:cat Sammy, :dog Jack, :rabbit Henry}

(def lm1-len (lazy-byte-length lm1))
(println lm1-len); -> 143

(def ^ByteBuffer bb (ByteBuffer/allocate lm1-len))
(lazy-write lm1 bb)
(.flip bb)
(def lm2 (load-aamap bb))
(println lm2); -> {:cat Sammy, :dog Jack, :rabbit Henry}

;new in 0.3.2

(def lv1 (conj emptyLazyAAVector 1 2 3))
(def lm3 (conj lm2 [:list lv1]))
(println lm3); -> {:cat Sammy, :dog Jack, :list [1 2 3], :rabbit Henry}

(def lm3-len (lazy-byte-length lm3))
(println lm3-len); -> 232

(def ^ByteBuffer bb (ByteBuffer/allocate lm3-len))
(lazy-write lm3 bb)
(.flip bb)
(def lm4 (load-aamap bb))
(println lm4); -> {:cat Sammy, :dog Jack, :list [1 2 3], :rabbit Henry}
```
