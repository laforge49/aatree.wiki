For saving data from disk and subsequently reloading it, two methods are provided:
 - (aatree.core.file-save ByteBuffer File) and
 - (aatree.core.file-load ByteBuffer File).

#### [Example](https://github.com/laforge49/aatree/blob/master/test/aatree/file_example.clj)
```
(ns aatree.file-example
  (:require [aatree.core :refer :all])
  (:import (java.nio ByteBuffer)
           (java.io File)))

(set! *warn-on-reflection* true)

(def opts (lazy-opts))
(def empty-map (new-sorted-map opts))

(let [bm1 (conj empty-map {:dog "Jack" :cat "Sammy" :rabbit "Henry"})
      bm1-len (byte-length bm1)
      ^ByteBuffer bb (ByteBuffer/allocate bm1-len)]
  (put-bytebuffer bm1 bb)
  (.flip bb)
  (file-save bb (File. "file-example.lazy")))

(let [^ByteBuffer bb (file-load (File. "file-example.lazy"))
      bm2 (load-sorted-map bb opts)]
  (println bm2)); -> {:cat Sammy, :dog Jack, :rabbit Henry}
```
