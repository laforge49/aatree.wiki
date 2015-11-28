[[API]]

Db file is a component that provides random file access. It builds on the [[Closer]] component.

Here are the functions to add this component to an option map:
```
(aatree.db-file file opts)
(aatree.db-file opts)
```
Both of the above functions return a new options map. In the second function, the options map must have a File object
associated with the :db-file key.

The following functions are also supported by db-file:
```
(aatree.core.db-file-empty? opts)
(aatree.core.db-file-force opts)
(aatree.core.db-file-read byte-buffer position opts)
(aatree.core.db-file-write byte-buffer position opts)
(aatree.core.db-file-write-root byte-buffer position opts)
```

See also [Db-file Options](Options#db-file-options).
