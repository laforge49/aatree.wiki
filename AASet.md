(New in 0.3.3.)

[[API]]

aatree.AASet is fully compatible with [clojure.core/sorted-set](https://clojuredocs.org/clojure.core/sorted-set).
But as it implements the Indexed interface, it supports the [nth](https://clojuredocs.org/clojure.core/nth) method for accessing content by position.

Depending on how it is configured, an AASet can be either a [[Basic Set]] or a [[Lazy Set]].

extends clojure.lang.APersistentMap

implements [clojure.lang.IObj
                clojure.lang.Reversible
                clojure.lang.Sorted
                clojure.lang.Counted
                clojure.lang.Indexed
                aatree.nodes.INoded]

[source](https://github.com/laforge49/aatree/blob/master/src/aatree/AAMap.clj)
