[[API]]

Calf is a small database written using lazy aatree structures, [[Closer]], [[Db File]] and [[Db Agent]]. On disk there are two blocks which are written alternately, which makes it a C.O.W (Copy-On-Write) database. When opened, both blocks are read and the newest valid block is used. (Each block contains a transaction count and a checksum.)

Calf uses the following key vectors to organize its contents:
- [:transaction-count] The number of times the database has been updated.
- [:uber-map :app-map] Location of application data.

The API is quite short:
- (aatree.calf.calf-open file block-size) Opens the database. The top-level data structure held by the database is a lazy sorted map. The updated opts map is returned.
- (aatree.calf.calf-open this file block-size) Opens the database. The updated options map (this) is returned.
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
        app-map (db-get-state calf [:uber-map :app-map])
        _ (is (= app-map nil))
        _ (db-update calf
                     (fn [db db-state]
                       (assoc-in db-state [:uber-map :app-map :fun] "Clojure")))
        fun (db-get-state calf [:uber-map :app-map :fun])
        _ (is (= fun "Clojure"))
        _ (is (= (db-transaction-count calf) 3))
        _ (close-components calf)])

  (let [calf (calf-open (File. "calf-test.calf") 10000)
        _ (is (= (db-transaction-count calf) 3))
        fun (db-get-state calf [:uber-map :app-map :fun])
        _ (is (= fun "Clojure"))
        _ (close-components calf)]))
```
