The "See also" section of an endpoint is fetched from its entry in `resources/endpoints/`.

Here's an example:

> resources/endpoints/search-users-get.md
>
>     :introduction
>
>     A user search that is faster and with more search options than GET /users.
>     Normally used to search for a single user.
>
>     :relevant-endpoints
>
>     GET /users
>     GET /search/users/{query}
>    
>     :relevant-types user

Under the `:relevant-endpoints` key, we list endpoints on separate lines. The endpoints are identified by HTTP method and path. 

**Tip:** You can safely copy the title of an endpoint page to get this identifier.

The `:relevant-types` are linked to by their name, separated by a space.