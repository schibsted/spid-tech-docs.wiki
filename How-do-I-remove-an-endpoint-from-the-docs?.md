It depends. Is it removed from the API entirely, or should it just not be documented?

- **Removed from the API**

  In this case, remove it from the routes-file and run `./import-endpoints.sh`. To avoid needless cruft,
  you should also remove the endpoint metadata file in `resources/endpoints/`.

- **Not documented**

  Adding it to `resources/endpoint-blacklist.edn` will remove it from the docs site. It is completely ignored.
  Remember to add a description of why it shouldn't be listed.

- **It's deprecated**

  In this case, we still document the endpoint, but it is removed from the front page,
  and added to http://preview-docs.spid.no/deprecated/ instead. Just add the `deprecated` flag
  to the routes file.

  ```
  'deprecated' => '2.10',
  ```