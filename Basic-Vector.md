[[API]]

A basic vector is an [[AAVector]] with the simplest configuration--lazy desequencing and resequencing operations are not supported.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyAAVector - An immutable empty AAVector.
  - (create-aavector) - Returns emptyAAVector.
  - (create-aavector [[opts|Options]]) - Returns an immutable empty AAVector. (There are currently no options which apply to basic vectors.)
  - (addn basic-vector ndx val) - Returns a basic vector with the additional value. (The count has been increased by 1.)
  - (dropn basic-vector ndx) - Returns a basic vector without the value at the given index. (The count has been decreased by 1.)

#### [Examples](https://github.com/laforge49/aatree/blob/master/test/aatree/basic_vector_examples.clj)
```
(ns aatree.basic-vector-examples
  (:require [aatree.core :refer :all]))

(set! *warn-on-reflection* true)

(def opts (basic-opts))

(def bv1 (conj (new-vector opts) 1 2 3))
(println bv1); -> [1 2 3]

(def bv2 (addn bv1 0 0))
(println bv2); -> [0 1 2 3]

(def bv3 (addn bv2 3 20))
(println bv3); -> [0 1 2 20 3]

(def bv4 (dropn bv3 1))
(println bv4); -> [0 2 20 3]

(def s1 (seq bv4))
(println s1); -> (0 2 20 3)
(println (count s1)); -> 4

(def s2 (next s1))
(println s2); -> (2 20 3)
(println (count s2)); -> 3

(println (rseq bv4)); -> (3 20 2 0)
```
