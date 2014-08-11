The information presented on an endpoint page is taken from many sources. Here's an overview. Click the image to enlarge:

[![](https://raw.githubusercontent.com/spid-tech-docs/spid-tech-docs/master/wiki/images/endpoint-data-sources.png)](https://raw.githubusercontent.com/spid-tech-docs/spid-tech-docs/master/wiki/images/endpoint-data-sources.png)

- The routes file in the production code is the main source of information. Once the changes are on stage, run `./import-endpoints.sh`.
- Most endpoints have their own files in [`resources/endpoints`](https://github.com/spid-tech-docs/spid-tech-docs/tree/master/resources/endpoints), with some extra information.
- The general failure cases are listed in [`src/spid_docs/cultivate/endpoints.clj`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/src/spid_docs/cultivate/endpoints.clj)
- Examples for parameters in the example code are found in [`resources/example-params.edn`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/resources/example-params.edn), but note that some endpoints have their own versions in [their endpoint file](Endpoint-metadata).
- Sample responses are fetched from the actual API, using the script in [`src/spid_docs/sample_responses/definitions.clj`](https://github.com/spid-tech-docs/spid-tech-docs/blob/master/src/spid_docs/sample_responses/definitions.clj). [Sample responses](sample-responses)

### Okay, so how do I ...

- [... add links to the "See also" section?](How-do-I-add-links-to-See-also%3F)
- [... update an endpoint response description?](How-do-I-update-an-endpoint-response-description%3F)