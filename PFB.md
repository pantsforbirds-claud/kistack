# Pants for Birds fork of KiStack

CoolNamesAllTaken/kistack is our fork of [BackplaneWorks/kistack](https://github.com/BackplaneWorks/kistack)
(MIT; the American Embedded logo is not covered by the licence and isn't used by us). The claud fleet serves
these skills to its agents through our Backplane fork's `deploy/kistack.lock`. We change skills here rather
than filing upstream.

| Branch | What |
|---|---|
| `pfb/main` (default) | Our line: upstream plus our commits. Backplane's `deploy/kistack.lock` pins a commit of it. |
| `main` | Upstream's branch as forked; never pushed to. |
| `sync/upstream-<date>-<sha>` | Weekly upstream merges (`.github/workflows/pfb-upstream-sync.yml`), one PR each; a conflict gives a draft PR from `…-conflict`. Never merged automatically. |

Our changes (each a commit on `pfb/main`; they were patches in claud's `agents/backplane/adapters/kistack/`):

- `layout-placement`, `layout`, `schematic` SKILL.md: the fleet's headless workflow (the backplane MCP's
  `kicad_open`/`kicad_save` on a private working copy, `viewer_render` pictures, no `.backplane.json`, no live
  editor, no `kicad_edit` route op).
- `layout-placement` requirements: kicad-python 0.9.3 instead of 0.8.0, which can't unpack the
  `ReferencePoint` items every KiCad 10 footprint carries.

After a change here: `python3 scripts/kistack.py bump <commit>` in CoolNamesAllTaken/backplane (`pfb/main`),
then a signed backplane release and `backplane.py bump` in claud.
