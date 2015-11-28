[[API]]

Yearling is a database written using virtual aatree structures, [[Closer]], [[Db File]] and [[Db Agent]]. It is very similar to the [[Calf]] database, only it provides a facility for managing disk space--which those virtual data structures require. Think of Yearling as a framework ready to support things something like [B-trees](https://en.wikipedia.org/wiki/B-tree). The API is a bit long, but many of the functions are the same which work with the Calf database:
- (aatree.yearling.yearling-open file) Opens the database. The top-level data structure held by the database is a lazy sorted map. The updated opts map is returned.
- (aatree.yearling.yearling-open this file) Opens the database. The updated opts map (this) is returned.
- (aatree.core.db-get-sorted-map this) Returns the sorted aamap held by the database.
- (aatree.core.db-transaction-count this) Returns the number of updates that have been applied to the database.
- (aatree.core.db-allocated this) Returns the number of disk blocks which are either in-use or pending release.
- (aatree.core.db-allocate this) Allocates a disk block and returns its position within the file. *Callable only while updating the database.*
- (aatree.core.db-release-pending this) Returns an aavector of vectors, where each sub-vector contains:
  1. The time (in milliseconds) when a disk block was released.
  1. The sequence number of the database update which released the disk block. And
  1. The number of the disk block. (block-position / db-block-size)
- (aatree.core.db-release this block-position) Adds a disk block which is no longer in use to the vector of disk blocks that are pending release. *Callable only while updating the database.*
- (aatree.core.db-process-pending this age updates) Releases all the pending disk blocks whose release is at least as old as the age given (in milliseconds) and were the release was several updates back, as specified by the updates parameter. This function is called at the beginning of each update operation. *Callable only while updating the database.*

See also [Yearling Database Options](Options#yearling-database-options).

#### [Yearling Test](https://github.com/laforge49/aatree/blob/master/test/aatree/yearling_test.clj)
```
(ns aatree.yearling-test
  (:require [clojure.test :refer :all]
            [aatree.core :refer :all]
            [aatree.yearling :refer :all])
  (:import (java.io File)))

(set! *warn-on-reflection* true)

(deftest yearling
  (.delete (File. "yearling-test.yearling"))

  (let [opts (yearling-open (File. "yearling-test.yearling")
                            {:db-pending-count 99
                             :max-db-size 100000
                             :db-block-size 10000})
        _ (is (= (db-transaction-count opts) 2))
        aamap (db-get-sorted-map opts)
        _ (is (= aamap {}))
        _ (db-update (fn [aamap opts]
                       (assoc aamap :block (db-allocate opts)))
                     opts)
        aamap (db-get-sorted-map opts)
        _ (is (= aamap {:block 20000}))
        _ (is (= (db-transaction-count opts) 3))
        _ (is (= (db-allocated opts) 3))
        _ (is (= (count (db-release-pending opts)) 0))
        _ (db-update (fn [aamap opts]
                       (db-release (:block aamap) opts)
                       (dissoc aamap :block))
                     opts)
        _ (is (= (db-transaction-count opts) 4))
        aamap (db-get-sorted-map opts)
        _ (is (= aamap {}))
        _ (is (= (db-allocated opts) 3))
        _ (is (= (count (db-release-pending opts)) 1))
        _ (db-close opts)])

  (let [opts (yearling-open (File. "yearling-test.yearling")
                            {:db-pending-count 99
                             :max-db-size 100000
                             :db-block-size 10000})
        _ (is (= (db-transaction-count opts) 4))
        aamap (db-get-sorted-map opts)
        _ (is (= aamap {}))
        _ (is (= (db-allocated opts) 3))
        _ (is (= (count (db-release-pending opts)) 1))
        _ (db-update (fn [aamap opts]
                       (db-process-pending 0 1 opts)
                       aamap)
                     opts)
        _ (is (= (db-transaction-count opts) 5))
        aamap (db-get-sorted-map opts)
        _ (is (= aamap {}))
        _ (is (= (db-allocated opts) 2))
        _ (is (= (count (db-release-pending opts)) 0))
        _ (db-close opts)])

  (Thread/sleep 200))
```
