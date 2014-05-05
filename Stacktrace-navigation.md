Don't worry about the messy stack trace, they're all messy. The trick is learning to read them. Basically: **Skip the stack trace, and read the messages.**

![](https://raw.githubusercontent.com/spid-tech-docs/spid-tech-docs/master/wiki/images/example-stacktrace.png)

In this example, there is a validation error. The article found in `implementing-sso.md` contains a `:sidebar` field which is unexpected. Looking at the [article pages](article-pages), we can surmise that it should have been `:aside`.  