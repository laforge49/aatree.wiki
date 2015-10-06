[[API]]

A basic map is an [[AAMap]] with the simplest configuration--lazy desequencing and resequencing operations are not supported.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyAAMap - An immutable empty AAMap.
  - (create-aamap) - Returns emptyAAMap.
  - (create-aamap [[opts|Options]]) - Returns an immutable empty AAMap. The opts map may contain a comparator to control the order of the entries.

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/basic_map_examples.clj)
```
(ns aatree.basic-map-examples
  (:require [aatree.core :refer :all]))

(set! *warn-on-reflection* true)

(def bm1 (conj emptyAAMap {:dog "Jack" :cat "Sammy" :rabbit "Henry"}))
(println bm1); -> {:cat Sammy, :dog Jack, :rabbit Henry}

(println (nth bm1 1)); [:dog Jack]

(println (reverse bm1)); -> ([:rabbit Henry] [:dog Jack] [:cat Sammy])
```
