When configured with aatree.core.standard-opts, the [[Sorted Map]] created by the aatree.core.new-sorted-map function is a standard, empty Clojure [sorted-map](https://clojuredocs.org/clojure.core/sorted-map).

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/standard_sorted_map_examples.clj)
```
(ns aatree.standard-sorted-map-examples
  (:require [aatree.core :refer :all]))

(set! *warn-on-reflection* true)

(def opts (standard-opts))

(def bm1 (conj (new-sorted-map opts) {:dog "Jack" :cat "Sammy" :rabbit "Henry"}))
(println bm1); -> {:cat Sammy, :dog Jack, :rabbit Henry}

(println (rseq bm1)); -> ([:rabbit Henry] [:dog Jack] [:cat Sammy])
```
