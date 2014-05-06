This error may look like this:

```
Error in /bundle.edn: Map literal must contain an even number of forms
```

A map literal in EDN looks like this:

```clj
{:key1 "value1"
 :key2 "value2"}
```

The first item is a key, the second is value. The third is a key, the fourth is a value.

In other words, maps in EDN must contain pairs of forms, key -> value.

This error complains that you have somehow ended up with an odd number of items. You might have removed a key without removing its value, or vice versa.