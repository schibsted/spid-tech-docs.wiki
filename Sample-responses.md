Sample responses are fetched from the API itself, using the definitions in [`src/spid_docs/sample_responses/definitions.clj`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/src/spid_docs/sample_responses/definitions.clj). This page contains all the details you need to know about how this file works, how to run it to refresh sample responses, how to tweak the generated output, and if need be, how to tweak the underlying Clojure implementation.

Sample responses are generated on the command line using `lein with-profile basic generate-sample-responses` and cached on disk. When the script is run, a few things happen:

* Credentials are looked up in `resources/config.edn`. If this file does not exist, the script cannot grab responses from the server.
* For each `defsample`
  * A request is made to the API
  * The request is cached in `generated/sample-response-cache`, e.g. [generated/sample-response-cache/campaign-post.edn](https://github.com/schibsted/spid-tech-docs/blob/master/generated/sample-response-cache/campaign-post.edn)
  * The response is fed through a ["washing step"](https://github.com/schibsted/spid-tech-docs/blob/master/src/spid_docs/sample_responses/wash.clj), which masks sensitive data, shortens down the length of lists, as well as perform other clean up to make the sample response more presentable
  * The generated response is put on file in `generated/sample-responses`, e.g. [`generated/sample-responses/email-email-status-get.json`](https://github.com/schibsted/spid-tech-docs/blob/master/generated/sample-responses/email-email-status-get.json)

When the script is re-run, the script will only fetch previously unfetched endpoints, and only generate missing endpoints:

* If a sample response has already been generated in `generated/sample-responses`, the corresponding `deftype` will be skipped entirely.
* If a `defsample` is already cached in `generated/sample-response-cache`, it will not be re-fetched.

## Regenerating/updating sample responses

If you wish to regenerate the sample response for an endpoint (e.g. because the washing rules had changed), you could delete the corresponding file in `generated/sample-responses` and re-run the script. This will regenerate the sample response using the cached response and the current washing rules.

If you wish to regenerate **all sample responses**, simply run the script like so:

```sh
lein with-profile basic generate-sample-responses :build-from-cache
```

This will regenerate all `.json` and `.jsonp` files from existing response caches (fetching the endpoints that aren't cached), using current washing rules. Beware that this approach does create some noise in that all randomly generated numbers and timestamps will change.

## Re-fetching sample responses

If you need to get a fresh response from the server, you need to delete the corresponding cache files in both `generated/sample-responses` and `generated/sample-response-cache`. When the script is rerun, it will re-fetch the missing endpoints and generate new sample responses.

If you need to regenerate everything, you can run the script like so:

```sh
lein with-profile basic generate-sample-responses :build-from-api
```

This will attempt to refetch everything and build it all from scratch. Beware that this will most likely fail at least once. Unless you are running against a clean sandbox, many `POST` requests will fail due to conflicting data (for instance, `POST /user` will not work without changing the email address). Even if you are running against a clean sandbox, there will be errors, because some steps require manual steps in between (more on this below). In general, running with `:build-from-api` is not recommended at this point.

## The anatomi of `defsample`

TODO

## Manual dependencies

TODO

## Gotchas when running sample responses

TODO