Db file is an options mixin that provides file access. Here are the functions to add this mixin to an option map:
```
(aatree.db-file file opts)
(aatree.db-file opts)
```
Both of the above functions return a new options map. In the second function, the options map must have a File object
associated with the :db-file key.

The following functions are also supported by db-file:
```
(aatree.core.db-close opts)
(aatree.core.db-read opts byte-buffer position)
```

See also [Db-file Options](Options#db-file-options).