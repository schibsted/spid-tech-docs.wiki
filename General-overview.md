The SPiD technical documentation consists of:

- **Guides**: Hands-on technical articles with code examples that work.
- **Working examples**: Minimal, but complete examples that can be cloned and run.
- **API reference**: Details on all the offered endpoints in the API.

As well as article pages on different topics.

## Building blocks

Data for the docs is pulled from several sources:

- **The API itself**: The routes-file (via the `/endpoints` endpoint) is used to build the comprehensive API endpoints list.
- **The tech-docs repo**: Contains additional information about endpoints, types and articles.
- **The working examples**: Snippets of code is extracted from the full examples, and used in the guides.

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

### resources/articles

.md files in this directory will be available as web pages with a URL
corresponding to the filename. `resources/articles/getting-started.md` is turned
into the page `/getting-started/`.

These markdown files support a few custom extensions: tabs and example
code. Details below.

#### Tabs

To create tabbed content, add a header starting with the string `:tabs`. Then
add individual tabs in sub-headers starting with the string `:tab`. End the tabbed
section with a header of the same level as you started and the text `/:tabs`. An
example visualizes how this works:

```md
## :tabs A tab container

### :tab PHP

Something about PHP in here.

### :tab Java

Something about Java in here

## /:tabs
```

Note that the sub-headings must be one level below the tabs heading,
and that the opening `:tabs` and closing `/:tabs` must be in the same
heading level.

#### Example code

One of the goals of the SPiD documentation is for it to be fully automated and
verifiable. This means that code examples must stem from real code-bases that
can be run and tested. All code used in the docs live in the example code git
submodule (at [resources/example-repos](./resources/example-repos)). To insert a
snippet of code from this repository into your pages, you can use the
`<spid-example>` custom extension.

First, the code example to be extracted must be commented. The syntax varies by
language. For Java and PHP, it looks like this:

```java
/** Fetch user information and add to session */
@RequestMapping("/create-session")
String createSession(@RequestParam String code, HttpServletRequest request) throws SPPClientException, SPPClientResponseException, SPPClientRefreshTokenException {
    SPPClient client = createUserClient(code);
    JSONObject user = client.GET("/me").getJSONObject();
    HttpSession session = request.getSession();
    session.setAttribute("user", user);
    session.setAttribute("client", client);
    return "redirect:/";
}
/**/
```

Start with a comment `/** ... */` and end the example with `/**/`. Then refer to
this example in the markdown page with the path to this file and the leading
comment:

```
<spid-example lang="java"
              src="/sso/src/main/java/SingleSignOnController.java"
              title="Fetch user information and add to session"/>
```

We refer to code snippets with the full comment string instead of an
ID because this keeps the sample code nice and readable for those who
clone it directly.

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
