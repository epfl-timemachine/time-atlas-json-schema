# time-atlas-json-schema

The source of truth for JSON Schemas for the Time Atlas internal data model,
the Research Data Entities (RDE) Model. Schemas live in `rde/`.

## GitHub Pages

After deployment, each schema is available at its `$id`, for example:

<https://epfl-timemachine.github.io/time-atlas-json-schema/rde/dataset.schema.json>

All cross-schema `$ref` values use the same base URL. The point of interest schema
uses `rde/point_of_interest.schema.json`, matching its filename.

To enable publishing:

1. In the repository's **Settings → Pages → Build and deployment**, set **Source**
   to **GitHub Actions**.
2. Push these files to `main`, or run **Validate and deploy schemas** manually
   from the Actions tab on `main`.

The [workflow](.github/workflows/pages.yml) runs the compatibility tests, checks
release packaging, and checks JSON syntax, IDs and reference targets on pull
requests and pushes to `main`. Successful builds on `main` deploy the JSON files
unchanged and a generated index page. The artifact contains only the schemas and
index; no static site generator is needed.
The `github-pages` environment must allow deployments from `main`.

Run the same build locally with Python 3:

```sh
python3 scripts/build_pages.py
```

The generated `_site/` directory is ignored by Git. The Pages builder checks
schema links, including JSON Pointer fragments. The separate unit tests also
check Draft 2020-12 schemas and representative valid and invalid RDE files.

## Consumption and versioning

The Pages URLs track `main` and their contents can change. They are useful for
inspection and schema discovery, but consumers should pin a tested version to
make validation reproducible.

The release format is a language-neutral `.tar.gz` package. The release workflow
attaches three assets (using `1.0.0` as an example):

| Asset | Contents |
| --- | --- |
| `time-atlas-rde-schemas-1.0.0.tar.gz` | `rde/*.schema.json` and an internal `manifest.json` |
| `time-atlas-rde-schemas-1.0.0.manifest.json` | The consumer pin: version, full source commit, schema IDs, per-file hashes, archive URL and archive SHA-256 |
| `SHA256SUMS` | SHA-256 checksums for both assets above |

The internal manifest contains the same metadata except the archive field, so
there is no self-referential archive checksum. Its `manifest_version` describes
the manifest format independently of the schema release version. Schemas are
packaged byte-for-byte from the tagged source. Archive ordering, timestamps and
ownership metadata are fixed to make rebuilds from the same source reproducible.

Register every schema locally under its `$id` so that `$ref` resolution uses the
same pinned bundle without fetching a potentially newer schema from Pages. Use
one release per validator registry and disable network fallback. The release
keeps the existing resolvable Pages IDs; its identity is pinned by the manifest,
source commit and hashes. Python's `referencing.Registry` supports loading these
resources directly; see the [referencing documentation](https://python-jsonschema.readthedocs.io/en/stable/referencing/).
Consumers with resolver mappings for `https://timeatlas.eu/rde/` must update those
mappings when adopting these IDs. PyPI, npm or Composer packages can later be
generated from the same release if useful; they should not become separately
maintained schema sources.

Before supporting multiple schema versions in one validator, introduce versioned
IDs and publish the corresponding immutable URLs. Copying the existing files into
versioned folders alone would leave their IDs and references pointing to `main`.

## Compatibility decisions before the first release

The `1.0.0` baseline makes these decisions explicit:

- All schemas declare JSON Schema Draft 2020-12, already used by the existing
  Python validators and supported by the PHP backend's Opis validator.
- `name` is a string. `type_in_file` is a required top-level array with at least
  one recognized type. Canonical long names are preferred; `hr`, `obs`, `poi` and
  `geom` are accepted for compatibility.
- `related_dataset_slugs` remains optional. When present, it is a nonempty array
  of strings.
- Individual RDE objects are validated through the existing references. The
  declared type list is not cross-checked against object contents, and the
  individual `rde_type` fields retain their existing string constraints.

Future releases use `MAJOR.MINOR.PATCH`. Rejecting previously valid files,
removing aliases, or changing the meaning of existing fields requires a major
version and a migration plan. Minor versions introduce compatible additions.
Patch versions cover documentation, tooling, and schema corrections that preserve
previously accepted data. A schema correction can restore support for values
already emitted by supported producers. Test changes with producers and consumers
to confirm they can handle the accepted values.

## Preparing a release

1. Update `VERSION` and `CHANGELOG.md`, run the tests, and commit the release
   contents. Use the version recorded in `VERSION` for the tag.
2. Enable [release immutability](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)
   in GitHub before publishing. Published assets and the associated tag will be
   protected against changes.
3. Push the release commit and its matching tag:

   ```sh
   version=$(cat VERSION)
   git tag -a "v$version" -m "RDE schemas $version"
   git push origin main
   git push origin "v$version"
   ```

4. The [release workflow](.github/workflows/release.yml) tests the schemas and
   tooling, checks that the tag matches both `VERSION` and the checked-out commit,
   builds the assets, and creates a draft GitHub Release with all three attached.
5. Review the draft and publish it. Draft assets are not yet available to public
   consumers. The workflow never silently replaces an existing release.

Build from a clean checkout locally with:

```sh
python3 scripts/build_release.py
```

The files appear in ignored `dist/`. On an uncommitted working tree, inspect a
preview with:

```sh
python3 scripts/build_release.py --allow-dirty --output dist/preview
```

Preview manifests have `source_dirty: true` and are rejected by the consumer tool.
After committing, rebuild from the clean source to obtain the final release
checksums. `--allow-dirty` cannot bypass the clean-source check for a tagged build.

## Integrating a consumer

Run these steps in the consuming repository after the release is published.
Copy `scripts/sync_schemas.py` from this repository's release tag into the
consumer's `scripts/` directory. It uses only the Python standard library and
requires Python 3.11 or newer; the application itself can use any language.

Download the selected release manifest as `rde-schemas.lock.json` and review its
version, source commit and archive hash:

```sh
curl --fail --location --output rde-schemas.lock.json \
  https://github.com/epfl-timemachine/time-atlas-json-schema/releases/download/v1.0.0/time-atlas-rde-schemas-1.0.0.manifest.json

python3 scripts/sync_schemas.py \
  --manifest rde-schemas.lock.json \
  --destination validation/schemas
```

The sync command downloads the pinned archive, verifies its checksum and complete
contents before changing schemas, then copies them into the destination. It
removes obsolete `.schema.json` files and preserves unrelated files. Reserve the
destination's schema files for this generated set. `--archive /path/to/bundle.tar.gz`
can supply an already downloaded archive for offline installation.

Use the appropriate destination for each service:

| Consumer | Destination |
| --- | --- |
| Data production | `validation/schemas` |
| Backend | `resources/schemas/rde` |
| Frontend repository | `apps/ingest-assistant/timeatlas-information/validation/schemas` |

Commit the manifest, sync script and generated schema files together. CI checks
the complete local set without network access:

```sh
python3 scripts/sync_schemas.py \
  --manifest rde-schemas.lock.json \
  --destination validation/schemas \
  --check
```

Check mode rejects missing, extra or changed schema files. The reviewed manifest
is the integrity pin; hashes do not authenticate an independently edited manifest.
Consumer CI must also run its own representative RDE validation tests. Include the
pinned files in application/container artifacts; the Python writer package should
include its selected bundle and manifest as package data when it adopts them.

To upgrade, fetch an explicitly selected newer manifest, run sync, and open a pull
request containing the resulting diff and consumer test results. A scheduled
updater can automate that proposal. A newer release should not break CI for a
correctly pinned consumer. To roll back, restore the previous manifest and schema
files together.
