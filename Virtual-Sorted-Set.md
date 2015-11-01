[[API]]

When configured with aatree.core.virtual-opts, the [[Sorted Set]] created by the aatree.core.new-sorted-set function is a virtual empty [AASet](https://github.com/laforge49/aatree/blob/master/src/aatree/AASet.clj), which can be larger than will fit in memory.

Functions like byte-size **should not** be called, as these functions now have side-effects.
vect