This error happens when an endpoint returns a type that is unknown to the tech-docs site.

The types of objects returned from the API is shared across many endpoints. To keep it DRY, we keep information about types separately.

Each type has a file in the [`resources/types/`](https://github.com/spid-tech-docs/spid-tech-docs/tree/master/resources/types) folder. See [Type definitions](Type-definitions) for details.