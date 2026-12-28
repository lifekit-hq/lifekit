# Example run: `examples/jane-doe/`

A captured run of three lifekit commands against the bundled example instance. Jane Doe is a fictional person; every file in `examples/jane-doe/` is invented.

Run on 28 December 2026 from a clean checkout of this repository. The morning brief prints the current date, so the date line will differ on another day.

## Setup

```bash
pip install -e .
export LIFEKIT_ROOT="$(mktemp -d)/jane-doe"
cp -r examples/jane-doe "$LIFEKIT_ROOT"
```

`LIFEKIT_ROOT` points lifekit at a copy of the example instance, so the run never writes to `~/.life/`.

## `lifekit status`

```
instance: <your copy of examples/jane-doe>
  domains: 7 file(s)
  routines config: present
  scout sources: present
```

## `lifekit run morning-brief`

```
# Morning brief — Monday, 28 December 2026

**Today**
_(calendar stub — wire your runtime's calendar integration for 2026-12-28)_

**News**
_(news fetch stub — top topics from topics.yaml:)_
- **example_topic** — keywords: 

**Breakfast**
_(nutrition profile present but no goals/breakfast captured — fill those subsections)_
```

The brief is informative by default. It names what is missing in the data layer instead of inventing content.

## `lifekit refresh --dry-run`

```
date updates: 7
inferred gaps in gaps.md: 1
```

A dry run shows what would change. Drop `--dry-run` to update the `last_updated` fields and append the inferred gaps.

## `lifekit scout --dry-run`

Not captured here. Scout fetches live sources, so it needs network access. Its offline behaviour is tested in `tests/test_scout.py`, where every fetcher is stubbed.

## Takeaway

A fresh lifekit instance with no curation produces honest output that guides the user toward what to fill in next. It does not invent content to fill the gaps.
