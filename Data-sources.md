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

You'll find the example repositories in resources/example-repos/ by language. Note that they are separate git repositories.

### The tech-docs repo:

The `resources/` folder contains additional information used by tech-docs:

```
articles
config.edn
config.sample.edn
endpoint-blacklist.edn
endpoints
example-params.edn
example-repos
filters.edn
frontpage.html
public
types
types.edn
```
