Db file is an options mixin that provides file access. Here are the functions to add this mixin to an option map:
```
(aatree.db-file ^java.io.File file opts)
(aatree.db-file ^java.io.File opts)
```
Both of the above functions return a new options map. In the second function, the options map must have a File object
associated with the :db-file key.

See also [Db-file Options](Options#db-file-options).