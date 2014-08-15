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

If you wish to regenerate the sample response for an endpoint (e.g. because the washing rules have changed), you can delete the corresponding file in `generated/sample-responses` and re-run the script. This will regenerate the sample response using the cached response and the current washing rules.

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

This will attempt to refetch everything and build it all from scratch. This will fail at least once. Unless you are running against a clean sandbox, many `POST` requests will fail due to conflicting data (for instance, `POST /user` will not work without changing the email address). Even if you are running against a clean sandbox, there will be errors, because some steps require manual steps in between (more on this below). In general, running with `:build-from-api` is not recommended at this point.

## The anatomy of `defsample`

The `defsample` macro has many elements, most of them optional. The basic anatomy is:

```clj
(defsample name [dep other-name]
  GET "/path" {:params 42})
```

`name`, dependencies and parameters are all optional. A minimal `defsample` only has an HTTP method and a path:

```clj
(defsample GET "/status")
```

This will generate a sample response in the file [`generated/sample-responses/status-get.json`](https://github.com/schibsted/spid-tech-docs/blob/master/generated/sample-responses/status-get.json) (and the corresponding jsonp file).

### Names and dependencies

A `defsample` can be given a name. The purpose of the name is to be able to use the generated sample response as input to generate another sample response. One example of this is the "create user" sample response. A user is needed in order to generate many other sample responses, so early in `definitions.clj`, you will find this:

```clj
(defsample johndoe
  POST "/user" {:email "john@doe.com" :displayName "John Doe" :name "John Doe"})
```

`johndoe` is an arbitrary name used for this sample. Whenever an endpoint requires a user, you can use the `johndoe` one like so:

```clj
(defsample [user johndoe]
  GET "/user/{userId}/transactions" {:userId (:userId user)})
```

The parameter definition in this case should be read as "bind the result of the sample response `johndoe` to the local name `user`", much like a `let` form. The params use regular Clojure code to select the `:userId` from that user and use that as a parameter when getting all transactions for a user.

Some endpoints even have both a name and dependencies. That simply means that they both depend on previously generated data as input, and that other endpoints depend on the result of them. An example is fetching all orders from a user:

```clj
(defsample johndoes-orders [user johndoe]
  GET "/user/{userId}/orders" {:userId (:userId user)})
```

Both the user and their orders are used to look up an order for a specific order:

```clj
(defsample [user johndoe
            orders johndoes-orders]
  GET "/user/{userId}/order/{orderId}" {:userId (:userId user)
                                        :orderId (:orderId (first (vals orders)))})
```

### Multiple samples for the same endpoint

Note that some endpoints have multiple sample responses defined. When this is the case, only the first one will actually generate a sample response to display on the endpoint page. Any duplicates are solely used as input to other `deftype`s.

One example of this is `POST /user/{userId}/charge`. It is not possible to capture, complete AND cancel the same order. For this reason, the charge endpoint is used several times in `definitions.clj` in order to create input to the endpoints that capture, cancel and complete orders.

## Manual dependencies

The sample response script is not fully automated, because not everything can be done through the API. Additionally, the demo account needs to be set up with the correct permissions. While hammering out the details, we had to adjust access for a few endpoints in the Kodemaker client. If this script is to be re-run against a different client or environment at a later stage, whenever something fails with a 4XY error, make sure the client has the correct permissions.

The script must be run at least twice. After the first run, you must log in with the demo user and change its status to verified. Doing this requires access to the server log where you can grab the URL from the email being sent to the user at registration. After logging in and verifying, complete a purchase with a test credit card. Then run the script again, and it should run without issues.
