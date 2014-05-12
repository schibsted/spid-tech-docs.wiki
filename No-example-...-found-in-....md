The guides use snippets of code from the working examples repositories. This is to ensure that the normally dead code in the documentation is kept fresh.

This error complains that it can't find the correct snippet of code to include.

Let's look at an example:

```
No example "Build login URL" found in "/login/src/main/java/no/spid/examples/LoginController.java"
```

This error comes from an article saying:

```html
<spid-example lang="java" 
              src="/login/src/main/java/no/spid/examples/LoginController.java" 
              title="Build login URL"/>
```

We know that the LoginController referenced above does in fact exist, or the error message would complain about that instead. But the section `Build login URL` is not to be found.

The code to be extracted should be fenced in by comments like these:

```java

/** Build login URL */
public String getLoginURL() {
   // ...
}
/**/
```

Adding the comments back in - or pointing the example to where the snippet now resides - would solve the problem. Note the `/**/` that ends the block.

You'll find the example repositories in `resources/example-repos/` by language. Note that they are separate git repositories.