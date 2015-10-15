(New in 0.3.3.)

[[API]]

When configured with aatree.core.basic-opts, the [[Sorted Set]] created by the aatree.core.new-sorted-set function is an empty [AASet](https://github.com/laforge49/aatree/blob/master/src/aatree/AASet.clj).

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/basic_sorted_set_examples.clj)
```
(ns aatree.basic-sorted-set-examples
  (:require [aatree.core :refer :all]))

(set! *warn-on-reflection* true)

(def opts (basic-opts))

(def bs1 (conj (new-sorted-set opts) :dog :cat :rabbit))
(println bs1); -> #{:cat :dog :rabbit}

(println (nth bs1 1)); -> :dog

(println (rseq bs1)); -> (:rabbit :dog :cat)
```
