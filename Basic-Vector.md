[[API]]

A basic vector is an [[AAVector]] with the simplest configuration--lazy desequencing and resequencing operations are not supported.

The following are defined in [aatree.core](https://github.com/laforge49/aatree/blob/master/src/aatree/core.clj):
  - emptyAAVector - An immutable empty AAVector.
  - (create-aavector) - Returns emptyAAVector.
  - (create-aavector [[opts|Options]]) - Returns an immutable empty AAVector. (There are currently no options which apply to lazy vectors.)
