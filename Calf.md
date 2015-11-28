[[API]]

Calf is a small database written using lazy aatree structures. On disk there are two blocks which are written alternately, which makes it a C.O.W (Copy-On-Write) database. When opened, both blocks are read and the newest valid block is used. (Each block contains a transaction count and a checksum.) The API is quite short:
- (aatree.calf.calf-open file block-size) Opens the database. The top-level data structure held by the database is a lazy sorted map. The updated opts map is returned.
- (aatree.calf.calf-open file block-size opts) Opens the database. The updated opts map is returned.
- (aatree.core.db-close opts) Closes the database. The updated opts map is returned.
- (aatree.core.db-get-sorted-map opts) Returns the sorted aamap held by the database.
- (aatree.core.db-transaction-count opts) Returns the number of updates that have been applied to the database.
- (aatree.core.db-send-updater f opts) Uses send to call (f aamap opts) in the context of the database atom where aamap is the old contents of the database and the returned value is the updated contents. If an exception is thrown by f, the stack trace is printed and the exception is rethrown.
- (aatree.core.db-update f opts) Calls db-send and then waits for completion. If :send-update-timeout is specified in opts, then a timeout will occur after the given number of milliseconds.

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
        _ (is (= aamap {}))
        _ (db-update calf
                     (fn [db aamap]
                       (assoc aamap :fun "Clojure")))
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
