[[API]]

Closer is an options mixin that manages a stack of close functions. There are two functions:
```
(aatree.closer-trait.on-close this f name)
(aatree.closer.do-close this)
```
The on-close function pushes f and the name onto the close function stack, adds the stack to opts as needed,
loggs the open and returns the updated options map. Here is the signature of a close function:
```
(close-me opts)
```
The do-close function calls the close functions in the reverse of the order they were added to the stack. Close functions will only be called once for each occurrence on the close stack. And if a close function throws an exception it will be caught and logged but otherwise ignored.

See also [Closer Options](Options#closer-options).

### [Test](https://github.com/laforge49/aatree/blob/master/test/aatree/closer_test.clj)
```
(ns aatree.closer-test
  (:require [aatree.closer :refer :all]))

(set! *warn-on-reflection* true)

(do-close {})

(defn close-a [opts] (println "  close a"))
(defn close-b [opts] (println "  close b"))
(defn close-c [opts] (println "  close c"))

(let [opts (on-close close-a {})
      opts (on-close close-b opts)
      opts (on-close close-c opts)]
  (println "first close")
;-> first close
  (do-close opts)
;-> close c
;-> close b
;-> close a
  (println "second close")
;-> second close
  (do-close opts))
```
