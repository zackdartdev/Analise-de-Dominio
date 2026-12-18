# Domain analysis

Define what a business operation means before writing its API contract. This revision contains documentation only.

## Terminal

Run these commands from the repository root.

```sh
git ls-files
# Inspect rule changes across revisions
git log -p -- README.md
```

## Development notes

### Example · Importing orders

A customer submitted the same order twice. Did they buy twice, or retry after losing the first response?

| Input | Proposed behavior | Support evidence |
| --- | --- | --- |
| New external ID for this company | Create the order | Internal ID and source |
| Same ID and equivalent content | Return the existing order | Original ID and retry time |
| Same ID and a different quantity | Flag a conflict | Fields that changed |

Ask operations whether IDs are unique per company, store or channel. The answer determines the deduplication key.
