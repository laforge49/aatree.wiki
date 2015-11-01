[[API]]

When configured with aatree.core.virtual-opts, the [[Sorted Map]] created by the aatree.core.new-sorted-map function is a virtual empty [AAMap](https://github.com/laforge49/aatree/blob/master/src/aatree/AAMap.clj), which can be larger than will fit in memory.

Virtual data structures should only be created/updated in the scope of an update operation of a database like [[Yearling]]. Further, functions like byte-size **should not** be called, as these functions now have side-effects.
