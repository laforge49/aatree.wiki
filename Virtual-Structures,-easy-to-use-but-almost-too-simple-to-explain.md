Virtual persistent data structures are very easy to use, as all the database stuff is pretty much transparent to the application developer. You can query and update them the same way you query and update any Clojure persistent data structure.

First, you do need to open and close the database:
```
(let [opts (yearling-open (File. "my-database"))]
  .
  .
  .
  (db-close opts)
```
Between the open and the close, you can do queries and updates, like this:
```
  (println (db-get-sorted-map opts)); -> {}
  (db-update (fn [aamap opts]
               (assoc aamap :me "Hello world!"))
             opts)
  (println (db-get-sorted-map opts)); -> {:me Hello world!}
```
