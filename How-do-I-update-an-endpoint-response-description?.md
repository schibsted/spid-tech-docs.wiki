There are a few sources for this information. Let's look at an excerpt from the routes-file:

```php
'httpMethods' => array(
  'GET' => array(
    'responses' => array(
      array(
        'status' => 200,
        'description' => 'Returns all the email templates used by the system.',
        'type' => 'email-template-collection'
      )
    )
  )
)    
```

This will result in a header **Success: 200 OK**, with the description *Returns all the email templates used by the system* underneath. The fact that 200 means OK is stored in [`src/spid_docs/http.clj`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/src/spid_docs/http.clj).

And then the `type` (in this case, `email-template-collection`) is described from the [type definitions](Type-definitions). These can be found in [`resources/types.edn`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/resources/types.edn) and in [`resources/types/`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/resources/types/). They contain names, fields and descriptions for all types.

```clj
{:id :email-template-collection
 :name "Email template collection"
 :rendering :object
 :fields [{:name "change_password_notification"                            :type :email-template}
          {:name "post_expiration_autorenew_subscription_fail"             :type :email-template}
          {:name "post_thirdparty_signup"                                  :type :email-template}
          ;; ...
]}
```

[Read more about type definitions](Type-definitions).