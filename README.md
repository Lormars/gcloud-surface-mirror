# gcloud CLI surface mirror

An **unofficial, automatically-generated daily mirror** of the Python source that
ships inside the [Google Cloud CLI](https://cloud.google.com/sdk) (`gcloud`),
filtered down to Google's own code so that `git log` / `git diff` reads as a
**timeline of Google Cloud's command and API surface**.

Each commit is labelled with the gcloud version it was taken from (e.g. `gcloud 573.0.0`),
so diffing two commits shows exactly which commands, flags, and API methods Google
added, renamed, or removed between releases — including surface that isn't in the
public REST discovery docs.

> This is **not** an official Google release and is **not** open source. The code is
> © Google LLC, redistributed here from the publicly-downloadable gcloud CLI archive;
> individual files carry their own license headers (much of it Apache-2.0). This repo
> claims no ownership and exists for research/reference. If Google objects, it comes down.

## What's in here

Pulled from the `rapid` channel tarball each day and filtered to Google's own Python:

| Path | What it is |
|------|------------|
| `lib/surface/` | The full `gcloud` command tree — every group/command, its flags and help text |
| `lib/googlecloudsdk/generated_clients/` | Generated API clients (message types + methods) per API/version — where new/unannounced APIs first appear; incl. `apis/apis_map.py`, the API→version registry |
| `lib/googlecloudsdk/api_lib/` | Hand-written API wrappers (which endpoints get called, undocumented quirks) |
| `lib/googlecloudsdk/command_lib/` | Per-command helper logic |
| `lib/googlecloudsdk/core/`, `schemas/`, … | The rest of Google's own SDK Python (config, auth, resource parsing, declarative resource schemas) |
| `data/cli/gcloud_completions.py` | A single serialized dump of the entire command+flag tree — a one-file diff of the whole surface |
| `VERSION`, `RELEASE_NOTES` | Version pin + upstream changelog |

**Excluded as noise:** the vendored `third_party/` trees, the `platform/` bundle
(gsutil, bq, bundled CPython), launcher scripts, and all compiled bytecode
(`__pycache__/`, `*.pyc`). Working tree is ~200 MB of pure source.

## How it updates

A GitHub Actions workflow (`.github/workflows/mirror.yml`) runs daily, downloads the
latest `rapid`-channel gcloud tarball, re-applies the filter, and commits the result
only when something changed. It runs entirely on GitHub-hosted runners — nothing local.
