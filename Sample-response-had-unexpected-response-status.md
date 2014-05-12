When fetching sample responses, the actual response status is checked by looking up the status listed in the routes-file. If this does not match, there are usually one of two errors:

- **Something went wrong, and we got a 404, 500 or other error status.**

  There's probably something wrong with the script that fetches sample-responses. Maybe the item to be deleted was never created, or some parameter is spelled wrong, etc.

- **Everything worked, but we got an unexpected status code.**

  Maybe we got a `202` response status, but the routes-file says `200` is expected. This should be updated in the routes-file to match the actual behavior of the API.
