The SPiD technical documentation consists of:

- **Guides**: Hands-on technical articles with code examples that work.
- **Working examples**: Minimal, but complete examples that can be cloned and run.
- **API reference**: Details on all the offered endpoints in the API.

As well as article pages on different topics.

## Building blocks

Data for the docs is pulled from several sources:

- **The API itself**: The routes-file (via the `/endpoints` endpoint) is used to build the comprehensive API endpoints list.
- **The tech-docs repo**: Contains additional information about endpoints, types and articles.
- **The working examples**: Snippets of code are extracted from the full examples, and used in the guides.

All this information is merged together and used as a basis for building the tech-docs site. 

## Writing documentation

Documentation is stored in two main formats:

1. [Markdown](http://daringfireball.net/projects/markdown/syntax) is used for
   articles/guides as well as most blobs of text describing various aspects of
   API endpoints etc. Many
   [Github extensions](https://help.github.com/articles/github-flavored-markdown)
   are supported by [the parser](https://github.com/sirthias/pegdown).

2. [edn](https://github.com/edn-format/edn) is used for structured meta-data
   and content that is cross-linked or otherwise used across multiple places in
   the documentation. **edn** is like JSON on steroids. While JSON is
   "JavaScript Object Notation", edn is "Extensible Data Notation". It
   supports booleans, nil (null in JSON), strings, integers, floats, lists,
   vectors (arrays in JSON), maps (objects in JSON), sets, keywords (used for
   "special strings", like keys in maps, ids, etc) and more.

All documentation lives in the `resources/` directory.

### resources/public

Files in this directory will be served as is. Put anything you like here. Please
do not put HTML files that duplicate markup from the main site. If you want to
create a new page, look into creating an article instead of dumping a file here.

### resources/endpoints

These are markdown files that describe additional meta-data about endpoints.
The files have a tiny sliver of structure through the use of sectioning keys:

```text
:description

The endpoint description
```

The file is sectioned into key/value pairs where the colon-prefixed name is the
key, and all text up until the next key is the value.

### Other files in resources

In addition to these directories, there are various files that have specific
functionality.

#### resources/types.edn

Types used across many endpoints. Many types are defined inline for the
endpoints where they are used. If a type is used in more than one endpoint, this
is the place to define it, to enable cross-linking.

Types that don't have descriptions will not be linked. This is used for basic
types like strings and numbers, where additional explanation is not necessary.
