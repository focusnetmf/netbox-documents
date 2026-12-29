# NetBox Documents

As of 2026-12-29, verified against the code

## Purpose

This plugin attaches uploaded files or external URLs to NetBox objects through a single `Document` model. It runs inside a NetBox installation and delegates uploaded file storage to Django's `FileField`.

## Where to work

| Topic | Path |
| --- | --- |
| Plugin registration, NetBox version bounds, and settings defaults | `netbox_documents/__init__.py` |
| Document model, type choices, and storage paths | `netbox_documents/models.py`, `netbox_documents/utils.py` |
| Object panel and document form | `netbox_documents/template_content.py`, `netbox_documents/templates/netbox_documents/`, `netbox_documents/views.py`, `netbox_documents/forms.py` |
| REST router, viewset, and serializer | `netbox_documents/api/` |
| Schema and legacy data migrations | `netbox_documents/migrations/` |
| Django model and view tests | `netbox_documents/tests/` |
| Package metadata and publishing | `setup.py`, `.github/workflows/publish.yml` |

## Document creation

- In the web UI, start from the object detail panel. Its attach link passes `content_type` and `object_id` to the add view. `DocumentEditView.alter_object()` assigns them before the form selects the available document types.
- In the REST API, send `content_type` and `object_id` to the `documents` route. The serializer checks that the target exists when both fields are supplied, accepts Base64 file uploads, and exposes `assigned_object` on read.

## Pitfalls

- Keep the invariant in `Document.clean()`. Each document needs an object association and exactly one of an uploaded file or an external URL.
- Preserve the object panel's `restrict(user, 'view')` filter and permission checks on its buttons. The panel lists documents attached to the current object only.
- Treat `allowed_doc_types` as a web UI setting. An empty resolved list hides the panel, and the edit form retains the existing type as a choice. The API serializer does not apply this setting.
- Preserve the upload naming scheme when changing storage paths. Existing filenames are parsed by stripping the prefix before the first underscore. Calling `Document.delete()` on an upload also deletes the stored file.

## Release and checks

The only workflow trigger is `release: published`. Merging to `main` or pushing a tag alone does not publish. The workflow has no manual dispatch or NetBox deployment step.

The workflow strips an optional `v` from the release tag and compares it with the version in `netbox_documents/__init__.py`. Keep that version in sync with `setup.py`, which sets the package version. On a match, CI runs `python -m build`, publishes to PyPI, and attaches `dist/*` to the GitHub release. The `twine upload dist/*` command in `BUILD.md` and `CLAUDE.md` uploads to public PyPI directly and skips the version check, so do not run it as part of a build.

CI defines no test or lint commands. The tests use Django's `TestCase` and import NetBox components.
