This error may look like this:

```
No example found for parameter 'amount'. Add it to resources/example-params.edn
```

The values in `example-params.edn` are used to generate example request code. It might look something like this:

```java
Map<String, String> params = new HashMap<>() {{
    put("amount", "99");,
    put("orderItemId", "43");,
    put("description", "Some information");
}};

String responseJSON = sppClient.
    POST("/order/42/capture", params).
    getResponseBody();
```

It knows to set `amount` to `99` by looking it up in the [`resources/example-params.edn`](https://github.com/schibsted/spid-tech-docs/blob/master/resources/example-params.edn) map. This error message tells you that a new, unknown field has been introduced, and it needs an example of a value.