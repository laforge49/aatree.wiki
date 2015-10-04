[[API]]

A basic vector is an [[AAVector]] with the simplest configuration--lazy desequencing and resequencing operations are not supported.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyAAVector - An immutable empty AAVector.
  - (create-aavector) - Returns emptyAAVector.
  - (create-aavector [[opts|Options]]) - Returns an immutable empty AAVector. (There are currently no options which apply to basic vectors.)
  - (addn basic-vector ndx val) - Returns a basic vector with the additional value. (The count has been increased by 1.)
  - (dropn basic-vector ndx) - Returns a basic vector without the value at the given index. (The count has been decreased by 1.)
