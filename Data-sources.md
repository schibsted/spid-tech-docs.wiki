Data for the documentation site is pulled from several sources. Here's an overview.

### The API itself:

- **The routes-file** 

  Running `./import-endpoints.sh` fetches data from the `/endpoints` endpoint from staging. This is then used
  to build the comprehensive API endpoints list. 

- **Each endpoint**

  Running `lein generate-sample-responses` runs through [a script](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/src/spid_docs/sample_responses/definitions.clj) of requests to the staging server, collecting sample responses to display in the examples. The data is washed of sensitive data.

### The working examples:

- The guides use snippets of code from the working examples repositories. This is to ensure that the normally
  dead code in the documentation is kept fresh.

You'll find the example repositories in `resources/example-repos/` by language. Note that they are separate git repositories.

### The tech-docs repo:

The `resources/` folder contains additional information used by tech-docs:

- `resources/articles/`

  `.md` files in this folder are turned into web pages with a URL corresponding
  to the filename. So `resources/articles/getting-started.md` is turned into the
  page `/getting-started/`.

- `resources/config.sample.edn`

  An example configuration file that you should copy. Remove the `.sample` part
  and fill with your own secrets.

- `resources/endpoint-blacklist.edn`

  Contains a list of endpoints that should not be described by the tech-doc site
  for various reasons.

- `resources/endpoints/`

  These are markdown files that describe
  [additional meta-data about endpoints](Endpoint-metadata).

- `resources/example-params.edn`

  The code that generates example requests uses these values. For instance, the
  `name` parameter should be set to `"John Doe"`

- `resources/filters.edn`

  Global descriptions for the possible values of the `filters` request
  parameter.

- `resources/frontpage.html`

  Markup for the tech-docs frontpage, except for the API reference endpoints
  overview, which is generated.

- `resources/public/`

  Files in this directory will be served as is. Put anything you like here.
  Please do not put HTML files that duplicate markup from the main site. If you
  want to create a new page, look into creating an article instead of dumping a
  file here.

- `resources/types/`

  Types used across many endpoints. Many types are defined inline for the
  endpoints where they are used. If a type is used in more than one endpoint,
  this is the place to define it, to enable cross-linking.

- `resources/types.edn`

  A collection of the simplest type definitions.
