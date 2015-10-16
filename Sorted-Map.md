[[API]]

aatree.AAMap is fully compatible with [clojure.core/sorted-map](https://clojuredocs.org/clojure.core/sorted-map).
But as it implements the Indexed interface, it supports the [nth](https://clojuredocs.org/clojure.core/nth) method for accessing content by position.

The function aatree.core.new-sorted-map(opts), depending on how opts is configured, returns  a [[Clojure Sorted Map]], a [[Basic Sorted Map]] or a [[Lazy Sorted Map]].

extends clojure.lang.APersistentMap

implements [clojure.lang.IObj,
                clojure.lang.Reversible,
                clojure.lang.Sorted,
                clojure.lang.Counted,
                clojure.lang.Indexed,
                aatree.nodes.INoded]

[source](https://github.com/laforge49/aatree/blob/master/src/aatree/AAMap.clj)
