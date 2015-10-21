**Not Yet Working**

Calf is a small database written using lazy aatree structures. On disk there are two blocks which are written alternately, which makes it a C.O.W (Copy-On-Write) database. When opened, both blocks are read and the newest valid block is used. (Each block contains a transaction counter and a checksum.) The API is quite short:
- (calf-open file block-size) Opens the database. The top-level data structure held by the database is a lazy sorted map. The opts map is returned.
- (calf-open file block-size opts) Opens the database. The updated opts map is returned.
- (calf-close opts) Closes the database. The updated opts map is returned.
- (calf-get opts) Returns the sorted aamap held by the database.
- (calf-put aamap opts) Replaces the sorted aamap held by the database. **Incorrect!**

The calf-get and calf-put methods are thread-safe.

#### [Calf Test](https://github.com/laforge49/aatree/blob/master/test/aatree/calf_test.clj)
```
(ns aatree.calf-test
  (:require [clojure.test :refer :all]
            [aatree.core :refer :all]
            [aatree.calf :refer :all])
  (:import (java.io File)))

(set! *warn-on-reflection* true)

(deftest calf
  (.delete (File. "calf-test.calf"))

  (let [opts (calf-open (File. "calf-test.calf") 10000)
        _ (is (= (calf-transaction-count opts) 2))
        data (calf-get opts)
        _ (is (= data {}))
        data (assoc data :fun "Clojure")
        _ (is (= data {:fun "Clojure"}))
        _ (calf-put data opts)
        data (calf-get opts)
        _ (is (= data {:fun "Clojure"}))
        _ (is (= (calf-transaction-count opts) 3))
        _ (calf-close opts)])

  (let [opts (calf-open (File. "calf-test.calf") 10000)
        _ (is (= (calf-transaction-count opts) 3))
        data (calf-get opts)
        _ (is (= data {:fun "Clojure"}))
        _ (calf-close opts)]))
```
