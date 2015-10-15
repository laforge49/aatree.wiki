[[API]]

A basic map is a [[Sorted Map]] with the simplest configuration--lazy desequencing and resequencing operations are not supported.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyAAMap - An immutable empty AAMap.
  - (create-aamap) - Returns emptyAAMap.
  - (create-aamap [[opts|Options]]) - Returns an immutable empty AAMap. The opts map may contain a comparator to control the order of the entries.

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/basic_sorted_map_examples.clj)
```
(ns aatree.basic-sorted-map-examples
  (:require [aatree.core :refer :all]))

(set! *warn-on-reflection* true)

(def opts (basic-opts))

(def bm1 (conj (new-sorted-map opts) {:dog "Jack" :cat "Sammy" :rabbit "Henry"}))
(println bm1); -> {:cat Sammy, :dog Jack, :rabbit Henry}

(println (nth bm1 1)); [:dog Jack]

(println (rseq bm1)); -> ([:rabbit Henry] [:dog Jack] [:cat Sammy])
```
