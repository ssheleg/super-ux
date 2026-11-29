# Contributing to super-ux

Thanks for looking. This repo is a **content repo**: almost everything an
agent reads is markdown, and the only executable parts are a zero-dependency
installer CLI, a stdlib linter that ships into your projects, and a stdlib
validator that keeps the whole thing honest.

## Repo layout

```
plugins/super-ux/
  skills/<skill>/SKILL.md        the four agent skills
  skills/<skill>/references/     each skill's OWN copy of the contracts it links
  skills/references/             the SOURCE OF TRUTH for those contracts
  commands/*.md                  the /ux slash commands
  scripts/ux_lint.py             the linter seeded into target projects
                                 (ux_doctor.py and brand_lint.py sit beside it;
                                  every one of the three is seeded by a command,
                                  and validate_seeded_scripts proves it)
cursor/rules/*.mdc               the same methodology for Cursor
templates/                       what gets seeded into a project's docs/ux/
bin/super-ux.js                  the npx installer (zero dependencies)
install.sh                       POSIX fallback for the Cursor channel
test/validate.py                 the test suite (stdlib only)
test/sync_references.py          regenerates the per-skill contract copies
test/release_preflight.py        run before tagging — is HEAD ahead of origin?
```

**Why the contracts are duplicated:** the skills CLI ships only a skill's own
directory, so a sibling `skills/references/` arrives dangling on every
non-Claude agent. `skills/references/` is the source of truth; the per-skill
copies are generated and must stay byte-identical. Never edit a copy by hand.

## The loop

```sh
# 1. edit
# 2. if you touched plugins/super-ux/skills/references/:
python3 test/sync_references.py
# 3. always:
python3 test/validate.py
```

`validate.py` is a gate CI runs nightly at 23:00 Europe/Warsaw and on
deliberate frozen-PR `ready_for_review` promotion. Manual dispatch is diagnostic,
not PR ruleset admission; opened/synchronize/push events do not run the suite. It checks manifests
and the four-way version sync, skill/command/rule front-matter and the
description canon, template presence, the shipped contract copies, that every
asset the installer copies is covered by `package.json` `files[]`, that the
hard rule embedded in `/ux-rule` matches `templates/claude-rule.md`, that
`CHANGELOG.md` has no duplicate release headings, and that every relative
markdown link resolves.

If you add a rule to the methodology, add the check that fails when someone
breaks it. A prose rule nobody can verify is a suggestion.

## Conventions

- **English** for everything agent-facing. Skill descriptions follow the
  canon: they open with `Use when`, pair each Russian trigger beside its
  English equivalent, and keep front-matter under 1024 characters.
- **One owner per fact.** A field, a rule, or a path is defined in exactly one
  file and referenced everywhere else. Two definitions is drift with a delay
  fuse — several past bugs were exactly this.
- **Line width ~78** in markdown, so diffs stay readable.
- **Stable IDs, never reused** (`SCN-NNN`, `FLW-NN`, `SCR-NN`, `ST-NNN`,
  `BP-NNN`, `PRN-NN`). Retired entries stay with a reason.
- Adding a practice to `best-practices.md`: next free `BP-NNN`, one practice
  per entry, `Do` / `Why` / `Apply when` / `Tags` / `Source` — plus `Checked`
  (an ISO date) from `BP-182` on. Tags from the taxonomy at the top of the
  file, under ~6 lines. Then wire it into `practice-selection.md` so it
  actually gets pulled by something.
- **Never stamp a `Checked` date you did not earn.** The field exists to make
  staleness visible; a date written to fill a column reports a verification
  nobody performed and is worse than no field at all. BP-001..181 carry none
  by decision — add one only when you have actually re-read the source.
  `python3 plugins/super-ux/scripts/bp_index.py --stale 12` reports what has
  aged and how many are undated.

## Testing a change end-to-end

The repo is not the artifact — test what a user actually installs:

```sh
# npm channel, from a packed tarball in a temp dir (never the working tree)
npm pack && mkdir -p /tmp/t && tar xzf super-ux-*.tgz -C /tmp/t
mkdir /tmp/t/proj && node /tmp/t/package/bin/super-ux.js --cursor /tmp/t/proj

# the seeded project must lint clean from the first second
cd /tmp/t/proj && python3 docs/ux/lint.py
```

## Invariants the validator asks for by name

Three gates exist because the same failure shape recurred and no single file
ever looked wrong:

- **`validate_stated_numbers`** — every count written in prose equals the
  artifact it counts. The README once advertised 181 practices against a
  catalog of 206 and 31 lint checks against 33, for months, with a green
  suite. Write a number, and a check recomputes it.
- **`validate_skill_parity`** — a skill exists in five places or it does not
  exist: its directory, `cursor/rules/<name>.mdc`, the system map's skill
  list, both manifest descriptions, and `commands/ux.md` so `/ux` can route
  to it. Adding a skill without adding its Cursor rule fails here.
- **`validate_seeded_scripts`** — every script an instruction tells a reader
  to run is copied there by some command. A hard rule that says
  "run `python3 docs/brand/lint.py`" while nothing installs that file is the
  defect this catches.

Two more that are easy to trip:

- **Hard rules live in `templates/`.** `claude-rule.md` and `vision-rule.md`
  are the only sources; the command or skill that installs one carries an
  identical embedded copy, and `HARD_RULES` in `test/validate.py` pairs
  them. Adding a rule means adding its row.
- **Every link in a skill is a shipping instruction.**
  `test/sync_references.py` copies the transitive closure of a skill's links
  into that skill, so `references/system-map.md` names contracts and links
  none. One link from the map to `brand-contract.md` once put all nine brand
  contracts inside every UX skill.

## Releasing (maintainer)

1. Bump the version in **four** places — `package.json`,
   `.claude-plugin/marketplace.json`, `plugins/super-ux/.claude-plugin/plugin.json`,
   and a new `## x.y.z — YYYY-MM-DD` section in `CHANGELOG.md`. The validator
   fails if they disagree.
2. `python3 test/validate.py` green, commit, push.
3. `python3 test/release_preflight.py` — it fetches and refuses when `HEAD`
   does not contain `origin/main`. A clean tree and a green validator say
   nothing about whether the remote moved while you worked; v0.27.0 shipped
   from a base four releases old for exactly that reason.
4. Tag `vX.Y.Z` and push branch and tag **together**: `git push --atomic
   origin main vX.Y.Z`. `--follow-tags` is not atomic — a rejected branch
   still lets the tag through, and CI will build a release from it.
5. The release workflow (armed by the `RELEASE_ENABLED` repo variable)
   validates, checks the tag against the manifests, creates the GitHub
   release from that CHANGELOG section, and smoke-tests `npx` from a clean
   cwd. When `PUBLISH_NPMJS` is armed it also publishes to npm with
   provenance — no separate human step.
6. Refresh local installs: the two commands in the README's
   "Keeping installs current".


### The family catalogue moves with the release

`sshlg-skills` — the launcher that installs and updates the whole ssheleg family — pins every
member's version in its own `skills.json`. **A release that does not bump that pin is invisible.**
`npx sshlg-skills list` keeps reporting the previous version, `update` keeps installing it, and
anyone comparing their install against `list` is told the wrong number with nothing to reveal it.

So a release is not finished at `npm publish`:

```bash
# in ssheleg/sshlg-skills
#   1. bump this member's "version" in skills.json
#   2. bump the launcher's own version, changelog
#   3. commit, then tag -- its own release.yml publishes it
git push --atomic origin main vX.Y.Z
npx --yes sshlg-skills@latest list   # the new number must appear here
```

There is no manual `npm publish` step in any repo in the family. Every one of
them carries a `release.yml` whose `publish` job runs on a `v*` tag with
`PUBLISH_NPMJS` armed, authenticating through `NPM_TOKEN` **and** OIDC
trusted publishing, and skipping the version if the registry already has it.

## Reporting problems

Open an issue with the agent and channel you used (Claude Code plugin, Cursor
rules, skills CLI, npx), the version (`npm view super-ux version` or
`plugin.json`), and what the agent did versus what the contract says it should
have done. A quote from the file it got wrong is worth more than a
description.

## Merging while hosted CI is unavailable

Hosted CI (GitHub Actions) is not running for this repository at the moment, so the required status checks are
switched off. A pull request is merged only when this repository's own checks were run locally on the pull request's
head and passed. The pull request records the command, its exit code and the commit SHA, and the merge is pinned to
that SHA (`gh pr merge --match-head-commit <sha>`). A check that did not run does not count as passing. The required
checks come back when hosted CI runs again.
