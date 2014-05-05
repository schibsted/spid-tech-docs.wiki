`.md` files in the `resources/articles` folder are turned into web pages with a URL
corresponding to the filename. So `resources/articles/getting-started.md` is turned
into the page `/getting-started/`.

They look like this:

```markdown
:title Getting started

:body

The text for the body goes here. It is parsed as markdown, so you
can have **bold** and [links](/).

:aside

This is the sidebar contents. It is entirely optional. Also markdown.
```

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
