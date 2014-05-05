This is a validation error. Before generating the site, we check that the data given matches our expectations, in an attempt at failing early instead of getting weird errors, and giving better error messages.

Let's look at a few examples:

```clj
Value does not match schema: {:articles {"/implementing-sso.md" {:sidebar disallowed-key}}}
```

The article found in `/implementing-sso.md` contains a `:sidebar` field which is unexpected. Looking at [the article pages](Article-pages), we can surmise that it should have been `:aside`.