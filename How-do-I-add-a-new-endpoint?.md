The list of endpoints is fetched from `/endpoints` in the API. So for simple endpoint changes, you should only have to change your `routes.api.2.php` file and then pull the changes into the docs site after it is deployed to staging.

Once your new endpoint is in the routes-file and available on staging, run:

```text
lein import-endpoints
```

in the tech-docs repo.