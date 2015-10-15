(New in 0.3.3.)

[[API]]

A basic set is an [[AASet]] with the simplest configuration--lazy desequencing and resequencing operations are not supported.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyAASet - An immutable empty AASet.
  - (create-aaset) - Returns emptyAASet.
  - (create-aaset [[opts|Options]]) - Returns an immutable empty AASet. The opts map may contain a comparator to control the order of the entries.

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
