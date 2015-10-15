[[API]]

A lazy map is an [[AAMap]] configured to support lazy deserializing and reserializing operations.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyLazyAAMap - An immutable empty lazy AAMap.
  - (create-lazy-aamap) - Returns emptyLazyAAMap.
  - (create-lazy-aamap [[opts|Options]]) - Returns an immutable empty AAMap. The opts map may contain a comparator to control the order of the entries as well as read-string options.
  - (lazy-byte-length lazy-map) - Returns the number of bytes needed to hold the serialized map.
  - (lazy-write lazy-map ByteBuffer) - Serializes the map into the byte buffer. Entries are serialized only when their serialized form has not been retained.
  - (load-aamap ByteBuffer) - Returns a lazy map with an internal reference to the byte buffer. Deserialization will be performed lazily, as needed.

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/lazy_map_examples.clj)
```
(ns aatree.lazy-sorted-map-examples
  (:require [aatree.core :refer :all])
  (:import (java.nio ByteBuffer)))

(set! *warn-on-reflection* true)

(def opts (lazy-opts))

(def empty-set (new-sorted-set opts))
(def empty-map (new-sorted-map opts))
(def empty-vec (new-vector opts))

(println (lazy-byte-length empty-map)); -> 1

(def lm1 (conj empty-map {:dog "Jack" :cat "Sammy" :rabbit "Henry"}))
(println lm1); -> {:cat Sammy, :dog Jack, :rabbit Henry}

(def lm1-len (lazy-byte-length lm1))
(println lm1-len); -> 143

(def ^ByteBuffer bb (ByteBuffer/allocate lm1-len))
(lazy-write lm1 bb)
(.flip bb)
(def lm2 (load-aamap bb))
(println lm2); -> {:cat Sammy, :dog Jack, :rabbit Henry}

(def lv1 (conj empty-vec 1 2 3))
(def lm3 (conj lm2 [:vct lv1]))
(println lm3); -> {:cat Sammy, :dog Jack, :vct [1 2 3], :rabbit Henry}

(def lm3-len (lazy-byte-length lm3))
(println lm3-len); -> 230

(def ^ByteBuffer bb (ByteBuffer/allocate lm3-len))
(lazy-write lm3 bb)
(.flip bb)
(def lm4 (load-aamap bb))
(println lm4); -> {:cat Sammy, :dog Jack, :vct [1 2 3], :rabbit Henry}

(def lm5 (conj empty-map {"b" :bandana "h" :hat}))
(def lm6 (conj lm4 [:map lm5]))
(println lm6); -> {:cat Sammy, :dog Jack, :vct [1 2 3], 
             ;     :map {b :bandana, h :hat}, :rabbit Henry}

(def lm6-len (lazy-byte-length lm6))
(println lm6-len); -> 341

(def ^ByteBuffer bb (ByteBuffer/allocate lm6-len))
(lazy-write lm6 bb)
(.flip bb)
(def lm7 (load-aamap bb))
(println lm7); -> {:cat Sammy, :dog Jack, :vct [1 2 3], 
             ;     :map {b :bandana, h :hat}, :rabbit Henry}

(def ls1 (conj empty-set "a" "c" "b"))
(def lm8 (conj lm7 [:set ls1]))
(println lm8); -> {:cat Sammy, :dog Jack, :map {b :bandana, h :hat}, 
             ;     :rabbit Henry, :set #{a b c}, :vct [1 2 3]}

(def lm8-len (lazy-byte-length lm8))
(println lm8-len); -> 440

(def ^ByteBuffer bb (ByteBuffer/allocate lm8-len))
(lazy-write lm8 bb)
(.flip bb)
(def lm9 (load-aamap bb))
(println lm9); -> {:cat Sammy, :dog Jack, :map {b :bandana, h :hat}, 
             ;     :rabbit Henry, :set #{a b c}, :vct [1 2 3]}
```
