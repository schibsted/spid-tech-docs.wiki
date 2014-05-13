Type definitions describe objects returned from the API, like [User](http://preview-docs.spid.no/types/user/) and [Order](http://preview-docs.spid.no/types/order/).

Each type has its own file in [`resources/types/`](https://github.com/spid-tech-docs/spid-tech-docs/tree/master/resources/types). The look like this:

```clj
{:id :name
 :name "Name"
 :rendering :object
 :fields [{:name "givenName"  :type :string}
          {:name "familyName" :type :string}
          {:name "formatted"  :type :string :description "Formatted full name, including all middle names, titles and suffixes as appropiate"}]}
```

The `:id` is used for lookup, `:name` for presentation, and then there's the `:rendering`. It tells the docs-site how to display this type: as an `:object`, or as an `:enum`.

#### Rendering :object

An object has `:fields`, each with its own `:name`, `:type` and (optional) `:description`.

#### Rendering :enum

An enum has `:values`, each with a `:value` and an (optional) `:description`.

```clj
{:id :order-type
 :name "Order type"
 :rendering :enum
 :values [{:value "0" :description "Purchase"}
          {:value "1" :description "Renew"}
          {:value "2" :description "Transfer"}
          {:value "3" :description "Re-purchase"}
          {:value "4" :description "Direct"}]}
```
