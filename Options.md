The optional parameter, opts, can be specified when creating a data structure or loading it and is used to govern a number of different behaviors. Note that the opts is NOT serialized, so generally the same opts map should be specified for both creation and loading.

#### :comparator

Sorted structures are, by default, sorted in native order using clojure.lang.RT/DEFAULT_COMPARATOR. This can be overridden with a java.util.Comparator passed in the opts map with the :comparator key. The effect is similar to passing a Comparator parameter when calling [sorted-map-by](https://clojuredocs.org/clojure.core/sorted-map-by).

#### :factory-registry