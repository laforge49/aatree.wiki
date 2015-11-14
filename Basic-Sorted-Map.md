[[API]]

When configured with aatree.core.basic-opts, the [[Sorted Map]] created by the aatree.core.new-sorted-map function is an empty [AAMap](https://github.com/laforge49/aatree/blob/master/src/aatree/AAMap.clj).

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/basic_sorted_map_examples.clj)
```
(ns aatree.basic-sorted-map-examples
  (:require [aatree.core :refer :all]))

(set! *warn-on-reflection* true)

(def opts (basic-opts))

(def bm1 (conj (new-sorted-map opts) {:dog "Jack" :cat "Sammy" :rabbit "Henry"}))
(println bm1); -> {:cat Sammy, :dog Jack, :rabbit Henry}

(println (nth bm1 1)); -> [:dog Jack]

(println (rseq bm1)); -> ([:rabbit Henry] [:dog Jack] [:cat Sammy])
```
