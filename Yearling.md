[[API]]

Yearling is a database written using virtual aatree structures, [[Closer]], [[Db File]] and [[Db Agent]]. It is very similar to the [[Calf]] database, only it provides a facility for managing disk space--which those virtual data structures require. Think of Yearling as a framework ready to support things something like [B-trees](https://en.wikipedia.org/wiki/B-tree). 

Yearling uses the following key vectors to organize its contents:
- [:transaction-count] The number of times the database has been updated. Which block is written to on completion of a database update depends on whether the transaction count is odd or even.
- [:last-node-id] The last node value id assigned to a virtual node.
- [:allocated] A mutable bit map of the allocated blocks.
- [:uber-map :release-pending] A vector of vectors, where each sub-vector contains:
  1. The time (in milliseconds) when a disk block was released.
  1. The sequence number of the database update which released the disk block. (the transaction count) And
  1. The number of the disk block. (block-position / db-block-size)
- [:uber-map :app-map] Location of application data.

The API is a bit long, but many of the functions are the same which work with the Calf database:
- (aatree.yearling.yearling-open file) Opens the database. The top-level data structure held by the database is a lazy sorted map. The updated opts map is returned.
- (aatree.yearling.yearling-open this file) Opens the database. The updated opts map (this) is returned.
- (aatree.core.db-allocated this) Returns the number of disk blocks which are either in-use or pending release.
- (aatree.core.db-allocate this) Allocates a disk block and returns its position within the file. *Callable only while updating the database.*
- (aatree.core.db-release-pending this) Returns an aavector of vectors, where each sub-vector contains:
  1. The time (in milliseconds) when a disk block was released.
  1. The sequence number of the database update which released the disk block. And
  1. The number of the disk block. (block-position / db-block-size)
- (aatree.core.db-release this block-position) Adds a disk block which is no longer in use to the vector of disk blocks that are pending release. *Callable only while updating the database.*
- (aatree.core.db-process-pending this age updates) Releases all the pending disk blocks whose release is at least as old as the age given (in milliseconds) and were the release was several updates back, as specified by the updates parameter. This function is called at the beginning of each update operation. *Callable only while updating the database.*
- (aatree.core.db-new-node-id this) Returns a unique id. Used to identify virtual node values.

See also [Yearling Database Options](Options#yearling-database-options).

#### [Yearling Test](https://github.com/laforge49/aatree/blob/master/test/aatree/yearling_test.clj)
```
(ns aatree.yearling-test
  (:require [clojure.test :refer :all]
            [medley.core :refer :all]
            [aatree.core :refer :all]
            [aatree.yearling :refer :all]
            [aatree.closer-trait :refer :all])
  (:import (java.io File)))

(set! *warn-on-reflection* true)

(deftest yearling
  (.delete (File. "yearling-test.yearling"))

  (let [yearling {:max-db-size   100000
                  :db-block-size 10000}
        yearling (yearling-open yearling (File. "yearling-test.yearling"))
        db-state (db-get-state yearling)
        _ (is (= (:transaction-count db-state) 2))
        _ (is (= (get-in db-state [:uber-map :app-map]) nil))
        _ (is (= (db-allocated yearling) 2))
        _ (db-update
            yearling
            (fn [db db-state]
              (assoc-in db-state [:uber-map :app-map :block] (db-allocate db))))
        db-state (db-get-state yearling)
        _ (is (= (:transaction-count db-state) 3))
        block (get-in db-state [:uber-map :app-map :block])
        _ (is (= block 20000))
        _ (is (= (db-allocated yearling) 3))
        _ (is (= (count (db-release-pending yearling)) 0))
        _ (db-update
            yearling
            (fn [db db-state]
              (println "new node id" (db-new-node-id db))
              (db-release db block)
              (dissoc-in db-state [:uber-map :app-map :block])))
        db-state (db-get-state yearling)
        _ (is (= (:transaction-count db-state) 4))
        _ (is (= (get-in db-state [:uber-map :app-map]) nil))
        _ (is (= (db-allocated yearling) 3))
        _ (is (= (count (db-release-pending yearling)) 1))
        _ (close-components yearling)])

  (let [yearling {:db-pending-count 99
                  :max-db-size      100000
                  :db-block-size    10000}
        yearling (yearling-open yearling (File. "yearling-test.yearling"))
        db-state (db-get-state yearling)
        _ (is (= (:transaction-count db-state) 4))
        _ (is (= (get-in db-state [:uber-map :app-map]) nil))
        _ (is (= (db-allocated yearling) 3))
        _ (is (= (count (db-release-pending yearling)) 1))
        _ (db-update
            yearling
            (fn [db db-state]
              (println "new node id" (db-new-node-id db))
              (db-process-pending db 0 1)
              db-state))
        db-state (db-get-state yearling)
        _ (is (= (:transaction-count db-state) 5))
        _ (is (= (get-in db-state [:uber-map :app-map]) nil))
        _ (is (= (db-allocated yearling) 2))
        _ (is (= (count (db-release-pending yearling)) 0))
        _ (close-components yearling)])

  (Thread/sleep 200))
```
