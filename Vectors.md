[[API]]

aatree.AAVector is fully compatible with [clojure.core/vector](https://clojuredocs.org/clojure.core/vector). But as it implements [aatree.nodes/FlexVector](https://github.com/laforge49/aatree/blob/master/src/aatree/nodes.clj), items can be added or dropped anywhere within the vector.

Depending on how it is configured, an AAVector can be either a [[Clojure Vector]], a [[Basic Vector]] or a [[Lazy Vector]].

extends clojure.lang.APersistentVector

implements [clojure.lang.IObj
                aatree.nodes.FlexVector
                aatree.nodes.INoded]

[source](https://github.com/laforge49/aatree/blob/master/src/aatree/AAVector.clj)
