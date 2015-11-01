[[API]]

When configured with aatree.core.virtual-opts, the [[Vector]] created by the aatree.core.new-sorted-map function is a virtual empty [AAVector](https://github.com/laforge49/aatree/blob/master/src/aatree/AAVector.clj).

Virtual data structures should only be created/updated in the scope of an update operation of a database like [[Yearling]]. Further, functions like byte-size **should not** be called, as these functions now have side-effects.
vect