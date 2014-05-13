There are a few sources for this information. Let's look at an excerpt from the routes-file:

```php
'httpMethods' => array(
  'GET' => array(
    'responses' => array(
      array(
        'status' => 200,
        'description' => 'Returns a status description.',
        'type' => 'email-status'
      ),
    )
  )
)
```

This will result in a header **Success: 200 OK**, with the description *Returns a status description* underneath. The fact that 200 means OK is stored in [`src/spid_docs/http.clj`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/src/spid_docs/http.clj).

And then the `type` (in this case, `email-status`) is described from the [type definitions](Type-definitions). These can be found in [`resources/types.edn`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/resources/types.edn) and in [`resources/types/`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/resources/types/). They contain names, fields and descriptions for all types.

```clj
{:id :email-status
 :name "Email status"
 :rendering :object
 :fields [{:name "exists",    :type :boolean, :description "If `true`, this email address exists in some form in SPiD"}
          {:name "available", :type :boolean, :description "If `true`, this email address may be used to register a new account"}
          {:name "verified",  :type :boolean, :description "If `true`, the owner has verified this address in SPiD."}]}
```

[Read more about type definitions](Type-definitions).