This is a validation error. Before generating the site, we check that the data given matches our expectations, in an attempt at failing early instead of getting weird errors, and giving better error messages.

Let's look at a few examples of `Value does not match schema:`

* **Example 1**
 
   ```clj
  {:articles {"/implementing-sso.md" {:sidebar disallowed-key}}}
  ```

  The article found in `/implementing-sso.md` contains a `:sidebar` field which is unexpected.
  Looking at [the article pages](Article-pages), we can surmise that it should have been `:aside`.

* **Example 2**

  ```clj
  {:example-params {"amount" (not (instance? java.lang.String 99))}}
  ```

  There's something wrong with the example parameters. We can see that `"amount"` is not a
  String like it should be, but it is instead the number `99`. 

* **Example 3**

  ```clj
  {:endpoints {"user/{userId}" {:name missing-required-key}}}
  ```

  The `user/{userId}` endpoint is missing its required `name` attribute. This is fetched from
  the PHP routes file, and has to be fixed there.

  Since the `path` attribute is used to identifiy endpoints in this error message, you'll get a slightly more
  cryptic version if `path` is missing:

  ```clj
  {:endpoints {(not (instance? java.lang.String nil)) {:path missing-required-key}}}
  ```
  
  It says that `path` is missing, and that the key is not a String like it should be, but instead a `nil`.

#### So, how do I know where to fix these things?

You can read up on the data sources in the [general overview](General-overview). If you want to dig deeper, take a look at the `load-content` function in [`src/spid_docs/content.clj`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/src/spid_docs/content.clj). You'll notice that the first keyword in the error message corresponds to a keyword in the map returned by that function.

#### Can I look at what the schema should be somewhere?

Yeah, it's all defined in [`src/spid_docs/validate_raw.clj`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/src/spid_docs/validate_raw.clj). If you want to read more about this data format, check out [the Schema readme](https://github.com/prismatic/schema).

