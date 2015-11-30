[[API]]

Calf is a small database written using lazy aatree structures, [[Closer]], [[Db File]] and [[Db Agent]]. On disk there are two blocks which are written alternately, which makes it a C.O.W (Copy-On-Write) database. When opened, both blocks are read and the newest valid block is used. (Each block contains a transaction count and a checksum.) The API is quite short:
- (aatree.calf.calf-open file block-size) Opens the database. The top-level data structure held by the database is a lazy sorted map. The updated opts map is returned.
- (aatree.calf.calf-open this file block-size) Opens the database. The updated options map (this) is returned.
- (aatree.core.db-get-sorted-map this) Returns the sorted application map held by the database.
- (aatree.core.db-transaction-count this) Returns the number of updates that have been applied to the database.

See also [Calf Database Options](Options#calf-database-options).

#### [Calf Test](https://github.com/laforge49/aatree/blob/master/test/aatree/calf_test.clj)
```
(ns aatree.calf-test
  (:require [clojure.test :refer :all]
            [aatree.core :refer :all]
            [aatree.calf :refer :all]
            [aatree.closer-trait :refer :all])
  (:import (java.io File)))

(set! *warn-on-reflection* true)

(deftest calf
  (.delete (File. "calf-test.calf"))

  (let [calf (calf-open (File. "calf-test.calf") 10000)
        _ (is (= (db-transaction-count calf) 2))
        aamap (db-get-sorted-map calf)
        _ (is (= aamap nil))
        _ (db-update calf
                     (fn [db db-state]
                       (assoc-in db-state [:uber-map :app-map :fun] "Clojure")))
        aamap (db-get-sorted-map calf)
        _ (is (= aamap {:fun "Clojure"}))
        _ (is (= (db-transaction-count calf) 3))
        _ (close-components calf)])

  (let [calf (calf-open (File. "calf-test.calf") 10000)
        _ (is (= (db-transaction-count calf) 3))
        aamap (db-get-sorted-map calf)
        _ (is (= aamap {:fun "Clojure"}))
        _ (close-components calf)]))
```
