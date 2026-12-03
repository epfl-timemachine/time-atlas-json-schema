# time-atlas-json-schema

JSON Schemas for the Time Atlas internal data model, the Research Data Entities
(RDE) Model. This repository is the source of truth for all 12 schemas in `rde/`.

Schemas use JSON Schema Draft 2020-12. The file envelope requires a nonempty
`type_in_file` list; writers should use canonical names such as
`historical_record`, `observation` and `dataset`. Legacy aliases remain accepted.

- [Deployment, releases and consumer integration](Deployment.md)
- [Release notes](CHANGELOG.md)
- [Current schemas on GitHub Pages](https://epfl-timemachine.github.io/time-atlas-json-schema/)

Applications should pin a release manifest and use its complete schema bundle
locally. The Pages URLs track `main` and are intended for inspection and discovery.

Run the compatibility and release-tooling checks with Python 3.11 or newer:

```sh
python3 -m pip install -r requirements-dev.txt
python3 -m unittest discover -s tests -v
```
