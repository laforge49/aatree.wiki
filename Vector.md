[[API]]

aatree.AAVector is fully compatible with [clojure.core/vector](https://clojuredocs.org/clojure.core/vector). But as it implements [aatree.nodes/FlexVector](https://github.com/laforge49/aatree/blob/master/src/aatree/nodes.clj), items can be added or dropped anywhere within the vector:
  - (aatree.core.addn basic-vector ndx val) - Returns a basic vector with the additional value. (The count has been increased by 1.)
  - (aatree.core.dropn basic-vector ndx) - Returns a basic vector without the value at the given index. (The count has been decreased by 1.)

Depending on how it is configured, an AAVector can be either a [[Clojure Vector]], a [[Basic Vector]] or a [[Lazy Vector]].

extends clojure.lang.APersistentVector

implements [clojure.lang.IObj
                aatree.nodes.FlexVector
                aatree.nodes.INoded]

[source](https://github.com/laforge49/aatree/blob/master/src/aatree/AAVector.clj)
