Here’s the aligned version for **LabLinks**:

````md
# Versioning

LabLinks uses repository-level [Semantic Versioning](https://semver.org/) for releases.

## Current Version Source

The root [`VERSION`](./VERSION) file is the single source of truth for the current LabLinks release.

Git tags should match that value with a leading `v`.

Example:

```text
v0.1.0-draft.1
````

## Release Stages

Before LabLinks reaches `1.0.0`, releases should use prerelease identifiers to signal maturity:

* `draft`
* `alpha`
* `beta`
* `rc`

Example progression:

```text
0.1.0-draft.1 -> 0.1.0-alpha.1 -> 0.1.0-beta.1 -> 1.0.0
```

## Bump Rules

* `PATCH` for editorial fixes, clarifications, non-breaking example updates, and other changes that do not alter protocol compatibility
* `MINOR` for backwards-compatible additions to the specification, schemas, APIs, or reference implementations
* `MAJOR` for breaking changes to the Claim Manifest, Lab Node API, compliance rules, or any behavior that would require consumers to change integration logic

## Specification and Claim Versions

LabLinks has two separate version concepts:

* the repository/specification release, tracked by [`VERSION`](./VERSION)
* the version of an individual claim manifest, tracked by the manifest's own `version` field

The `spec_version` field in a claim manifest identifies which LabLinks spec release that manifest targets.

A change to the repository version does not automatically require every published claim manifest to change its own manifest version.

## Release Hygiene

For each public release:

1. update [`VERSION`](./VERSION)
2. update [CHANGELOG.md](./CHANGELOG.md)
3. update version references in published docs where needed
4. create a matching git tag such as `v0.1.0-draft.1`

```
