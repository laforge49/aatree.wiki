When configured with aatree.core.standard-opts, the [[Vector]] created by the aatree.core.new-vector function is a standard, empty Clojure [vector](https://clojuredocs.org/clojure.core/vector).

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/standard_vector_examples.clj)
```
(ns aatree.standard-vector-examples
  (:require [aatree.core :refer :all]))

(set! *warn-on-reflection* true)

(def opts (standard-opts))

(def bv1 (conj (new-vector opts) 1 2 3))
(println bv1); -> [1 2 3]

(def s1 (seq bv1))
(println s1); -> (1 2 3)
(println (count s1)); -> 3

(def s2 (next s1))
(println s2); -> (2 3)
(println (count s2)); -> 2

(println (rseq bv1)); -> (3 2 1)
```
