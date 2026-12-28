# Artafac AST

**Reusable media asset template for Artafac.**

This repository defines the template and conventions for media assets referenced by Artafac artifacts. It is not the artist's private media archive.

## Responsibility

The media asset template should support:
- Stable asset identity and descriptive metadata.
- Media type, format, dimensions/duration where applicable.
- Original versus derivative relationships.
- Checksums and integrity verification.
- Rights, licensing, attribution, and provenance.
- References to storage locations without requiring one storage provider.
- Optional previews and alternate representations.

## Boundary with the other repositories

- **[artafac](https://github.com/worldwidewiz/artafac)** defines the system, artifact model, schemas, validation, and reusable UI template.
- **artafac-ast** defines the reusable media asset template.
- **artafac-tja** is planned as a private TJArt collection containing artifact records and media links/references, not media binaries.

The template must not assume that media URLs are permanent. Asset references should be replaceable while stable asset identity and integrity information remain intact.

## Status

Early development. The precise asset schema, packaging rules, and compatibility requirements are pending.

## Rights

Do not add unpublished artwork, private media, or third-party material to this public template repository.
