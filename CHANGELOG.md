# Changelog

## 1.0.1

- The Cancel button on the download progress bar now works. `update()` signals a
  cancellation through its return value, which was ignored, so the button sat
  there doing nothing while the download carried on.
- A validation error now highlights the field it belongs to. Problems in Context
  or Aliases both pointed at Domain.
- Validation messages no longer carry Lua's `chunk:line:` prefix.
- A key field containing the text `false` is accepted. The empty-key check now
  reads Odoo's raw boolean `false` rather than the normalised text, so a genuine
  value is no longer mistaken for an empty one.

## 1.0.0

- Read-only `execute_kw` / `search_read` connector for any Odoo model.
- Automatic `offset` / `limit` pagination, with detection of an endpoint that fails to advance.
- Configurable model, fields, domain, order, context and page size.
- Field aliases, with collision detection on both source and target.
- Many2one relations as display value, ID or JSON.
- Lists as line breaks, comma separated or JSON.
- Image URL fields handed to EasyCatalog as downloadable assets.
- Duplicate and empty key field values stop the sync instead of passing silently.
- HTTPS enforced for remote endpoints.
