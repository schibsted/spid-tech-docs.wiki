This error happens when an endpoint returns a type that is unknown to the tech-docs site.

The types of objects returned from the API is shared across many endpoints. To keep it DRY, we keep information about types separately.

Simple types can be added to `resources/types.edn`. Types with lots of fields and subtypes are better placed in the `resources/types/` folder in their own file. The data structure is the same for both. See [Type definitions](Type-definitions) for more information.