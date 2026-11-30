# Volunteering Data Named Query API

Named query endpoints over the volunteering data SPARQL endpoint. Each endpoint is defined in [`manifest.ttl`](manifest.ttl), with its SPARQL query and optional JSON-LD frame under [`sparql/`](sparql/).

## Running

Build the container image:

```sh
docker build -f Containerfile -t query .
```

Run it, giving the SPARQL endpoint to query:

```sh
docker run -p 8080:8080 -e NamedQuery__SparqlEndpoint=http://host.docker.internal:3030/sparql query
```


## License

Unless otherwise specified, all content in this repository and any copies are subject to [Crown Copyright](http://www.nationalarchives.gov.uk/information-management/re-using-public-sector-information/copyright-and-re-use/crown-copyright/) under the [Open Government License v3](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

Any code is dual licensed under the MIT license and the Open Government License v3.
