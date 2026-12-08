# Changelog

## 2.0.1

- Observations accept `true` and `false` for `part_of_point_of_interest`.
  String references and `null` are still valid.

## 2.0.0

- Points of Interest may omit either or both of `terrain_height` and
  `building_height`. Each field accepts a number when supplied.
- Align the 12-schema bundle and its envelope types with the production model.
- Dataset and Map objects accept only their declared fields. Maps keep their
  layer links and may include a four-coordinate `extent` or a null value.

To migrate a 1.x package, regenerate it with the current TimeAtlas producer or
exporter. Validate the resulting envelopes against the complete 2.0.0 bundle
before updating the consumer pin.

## 1.0.0

First shared RDE schema release, replacing independently maintained copies.

- Publish all 13 schemas as one versioned archive, with a source commit,
  per-file SHA-256 hashes, a consumer manifest and archive checksums.
- Declare JSON Schema Draft 2020-12 explicitly.
- Use the resolvable GitHub Pages IDs.
- Fix the file envelope: `name` is a string and `type_in_file` is a required,
  nonempty array of recognized types at the top level. Canonical long names are
  preferred; `hr`, `obs`, `poi` and `geom` remain accepted for compatibility.
- Preserve optional `related_dataset_slugs`; when supplied, it must be a
  nonempty list of strings.

Migration: old copies did not all enforce the same rules. Test existing data
against this release, update old URI resolver mappings, and load all schemas
locally from the same pinned bundle. Empty or unrecognized `type_in_file` values
are rejected. The list is not cross-checked against the types of individual
`rde_objects`; that existing behavior is unchanged.
