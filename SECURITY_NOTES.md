# Security baseline – 2026-12-25

- Anonymous `GET /recipes` → 200 OK, returns all recipes including `id: 3` with `"is_public": false` ("Secret family hot sauce").
- Anonymous `PATCH /recipes/1` → 200 OK, updates the recipe title to "Shakshuka (edited by anonymous)" with no identity check.
- Anonymous `DELETE /recipes/1` → 204 No Content, recipe `id: 1` is removed; later `GET /recipes` shows only `id: 2` and `id: 3`.
