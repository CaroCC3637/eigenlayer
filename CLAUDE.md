# CLAUDE.md — EigenLayer Operator Profile

## Repository Overview

This is an **EigenLayer node operator profile repository** for the operator **NodePhi**. It stores identity metadata and branding assets used to register and display the operator on the EigenLayer ecosystem (e.g., via [EasyNode](https://app.easy-node.xyz/)).

This is **not** a software project — it contains no source code, build systems, or tests.

## Repository Structure

```
.
├── metadata_2eo9skoBYodJQq9o0JvfuSnRS3R.json   # Operator metadata (name, website, description, logo URL, twitter)
├── 766364693432397732337663647a646f6261696b6c6a6668767a6a686271327a.png  # Operator logo image
└── CLAUDE.md                                     # This file
```

## Key Files

### `metadata_*.json`
- Contains the operator's display name, website, description, logo URL, and Twitter handle.
- The logo URL points to the PNG file hosted on GitHub via `raw.githubusercontent.com`.
- Format: flat JSON object with keys: `name`, `website`, `description`, `logo`, `twitter`.

### Logo PNG
- The hex-named PNG file is the operator's logo/avatar image.
- Referenced by the metadata JSON `logo` field.

## Development Conventions

- **Branch**: `master` is the default branch.
- **Commits**: Each commit typically adds or updates a single file. Use descriptive commit messages like `Add file <filename>` or `Update metadata`.
- **No build/test/lint steps**: There is no code to compile or test. Changes are limited to updating JSON metadata or replacing image assets.

## Common Tasks

- **Update operator metadata**: Edit the `metadata_*.json` file. Ensure the JSON remains valid.
- **Update logo**: Replace the PNG file. If the filename changes, update the `logo` field in the metadata JSON to match the new raw GitHub URL.
- **Validate metadata**: Ensure the JSON file is well-formed and all URLs are reachable.
