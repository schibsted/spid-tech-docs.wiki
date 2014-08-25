The list of endpoints is fetched from `/endpoints` in the API. So for simple endpoint changes, you should only have to change your `routes.api.2.php` file and then pull the changes into the docs site after it is deployed to staging.

Once your new endpoint is in the routes-file and available on staging, run:

```text
./import-endpoints.sh
```

in the tech-docs repo.

Once that is done tho, you might want to add more information. See [How do I edit an endpoint page?](How-do-I-edit-an-endpoint-page%3F)

**NB!** The endpoint cache built with `./import-endpoints.sh` is the authoritative source for endpoints. If you simply add a markdown file in `resources/endpoints/`, it will not be used by the app until a corresponding entry is added to `routes.api.2.php` and imported into the docs as described above. The `routes.api.2.php` file is part of the main application that serves the API, aka Reckoning/Core/SPiD Platform (e.g. not this repo).