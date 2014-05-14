Type definitions describe objects returned from the API, like [User](http://preview-docs.spid.no/types/user/) and [Order](http://preview-docs.spid.no/types/order/).

Each type has its own file in [`resources/types/`](https://github.com/spid-tech-docs/spid-tech-docs/tree/master/resources/types). They look like this:

```clj
{:id :name
 :name "Name"
 :rendering :object
 :fields [{:name "givenName"  :type :string}
          {:name "familyName" :type :string}
          {:name "formatted"  :type :string :description "Formatted full name, including all middle names, titles and suffixes as appropiate"}]}
```

The `:id` is used for lookup, `:name` for presentation, and then there's the `:rendering`. It tells the docs-site how to display this type:

- `:object`

  An object has `:fields`, each with its own `:name`, `:type` and (optional) `:description`.

- `:enum`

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

### Collections of types

When referring to a type in the routes file, you normally just use its name as a string:

```php
'type' => 'email-status'
```

but you can also refer to lists of types:

```php
'type' => '[voucher]'
```

and maps of types:

```php
'type' => '{subscriptionId subscription}'
```

This is then used when describing the return value on the site.

When using collection types in .edn files, the syntax is slightly different:

```clj
:type => :email-status                   ;; "Normal" object type
:type => [:voucher]                      ;; List type
:type => {:subscriptionId :subscription} ;; Map/object type. This means that the type is a JSON object
                                         ;; where the property names are subscriptionIds, and the values
                                         ;; are subscription objects
```