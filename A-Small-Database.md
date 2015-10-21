Calf is a small database written using lazy aatree structures. On disk there are two blocks which are written alternately, which makes it a C.O.W (Copy-On-Write) database. When opened, both blocks are read and the newest valid block is used. (Each block contains a transaction counter and a checksum.) The API is quite short:
- (calf-open file block-size) Opens the database. The top-level data structure held by the database is a lazy sorted map. The opts map is returned.
- (calf-open file block-size opts) Opens the database. The updated opts map is returned.
- (calf-close opts) Closes the database. The updated opts map is returned.
- (calf-get opts) Returns the sorted aamap held by the database.
- (calf-put aamap opts) Replaces the sorted aamap held by the database.

The calf-get and calf-put methods are thread-safe.