While most information about endpoints are fetched from the API itself, some metadata is stored in the tech-docs repo. Endpoint specific metadata can be found in [`resources/endpoints/`](https://github.com/spid-tech-docs/spid-tech-docs/tree/master/resources/endpoints).

The files are named from the path (stripped of special characters), postfixed with the method, all in lower case with dashes between words.

Example:

```
POST /bundle/{bundleId}/product/{productId}
```

is found at:

```
bundle-bundleid-product-productid-post.md
```

This may look a little strange, but we chose to place the http method last, so that POST/GET/DELETE are sorted together in the file listing.

The files are structured like this:

```
:introduction

Description of the endpoint. In markdown.

:relevant-endpoints

GET /some/other/endpoint
POST /some/other/endpoint
 
:relevant-types type-name

:example-params

param1: example-value
param2: another example value
```

All but `:introduction` are optional.

Let's take a look at what they mean:

- `:introduction` is the text that is displayed at the very top of the endpoint page. It supports markdown formatting.
- `:relevant-endpoints` is a newline-separated list of endpoints, that should be linked to under "See also"
- `:relevant-types` is a space-separated list of type names, also linked to under "See also"
- `:example-params` is a newline-separated list of parameter examples, used when generating sample request code. This should only be used when [the globally defined example-params](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/resources/example-params.edn) can't be used.
