# Athena Schemas

Public data formats for Athena-compatible credibility systems.

This repository defines JSON Schemas (and a minimal OpenAPI surface) for the *interoperable* objects in the Athena ontology.

## What's in this repo

- [schemas/entity.schema.json](schemas/entity.schema.json)
- [schemas/claim.schema.json](schemas/claim.schema.json)
- [schemas/evidence.schema.json](schemas/evidence.schema.json)
- [schemas/score.schema.json](schemas/score.schema.json)
- [schemas/dispute.schema.json](schemas/dispute.schema.json)
- [openapi.yaml](openapi.yaml) (reference)

## Versioning

Schema versions should align with methodology versions when possible.

Breaking changes should be released under a new MAJOR version and accompanied by a migration guide.

## Non-goals

- This repo does not define proprietary scoring weights or anti-gaming features.
- This repo does not ship production clients/SDKs (those can live in a separate repo if desired).

## License

Apache 2.0 License. See [LICENSE](LICENSE).
