# π official capabilities

Public source and versioned release packages maintained by the π team.
“Official” identifies the maintainer. π asks users to install a
capability and separately checks any host permissions it requests.

## Retired packages

The official install catalog currently has no active packages. These four
packages have been retired. Their sources, licenses, tags and release assets
remain available for historical references and version-bound tasks.

| Package | Format | Scope |
| --- | --- | --- |
| `study-notes-studio` | Skill | Study-note image planning and review handbook |
| `book-to-skill` | Skill | Book extraction and skill-package checks |
| `original-reading-annotations` | Plugin | OCR-backed annotations while preserving the source image |
| `learning-notes-manager` | Plugin | Add study knowledge to notes in π |

Each directory is a separately versioned package. A release contains only that
package. Sources, attribution, and licenses remain with the package. Host APIs,
private user material, approval decisions, note storage, and task state belong
to π.

The `capabilities` field is a version-specific request for a π host feature.
Only a package installed from this trusted catalog can use those claims, and
π applies its own authorization checks. The original annotation
package requests `image.annotate_original` and the notes manager requests
`learning_notes.append`.

## Install and update

π reads [`catalog.json`](catalog.json) for active releases and explicit
retirements. Each active entry identifies its immutable GitHub Release asset,
SHA-256, source commit and host requirements. `retired_package_ids` lists
packages withdrawn from new installs and updates.
The user chooses whether to install an update. A running task stays on its
recorded package version.

## Release a package

Review and merge the package change on `main`, tag that source commit as
`<package>-v<version>`, then run the **Publish capability** workflow with that
package, version, and source commit. The workflow validates and packages only
the named capability, publishes its immutable asset, and updates the catalog.
The current catalog blocks publishing a retired package, including when the
workflow is given a source commit from before retirement.
