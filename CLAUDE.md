# CLAUDE.md

Instructions for AI agents working in this repository.

## What this repo is

This is a **fork** of [robbietilton/Compositor](https://github.com/robbietilton/Compositor),
a native macOS image editor (Photoshop alternative), MIT licensed.

- **Language / build:** Swift, `Compositor.xcodeproj`, scheme `Compositor`. Requires macOS 26 / Xcode 26.
- **Why we forked:** to add stereoscopic and 360°/equirectangular image tooling for Light Sail VR.
  Upstream is a 2D compositor for photographers; our additions are out of scope for them.
- **Upstream is a solo maintainer** with a young codebase. Expect sporadic but sometimes
  sweeping refactors. Our architecture exists to survive that.

## Remote topology

| Remote | Points at | Use |
|---|---|---|
| `origin` | our fork | push and pull freely |
| `upstream` | `robbietilton/Compositor` | **fetch only — never push** |

## Branch model

| Branch | Role | Rule |
|---|---|---|
| `main` | pristine mirror of `upstream/main` | **Never commit here.** Only ever fast-forwarded from upstream. |
| `lsvr-main` | our default / integration branch | all our work lands here |
| `feature/*` | individual features, branched off `lsvr-main` | merged into `lsvr-main` when done |
| `fix/*` | fixes intended for upstream, branched off `upstream/main` | see "Contributing upstream" |

`main` staying pristine is what makes syncing painless — it guarantees the upstream pull is
always a clean fast-forward, and confines all conflict resolution to one controlled step.

## Hard rules

1. **Never commit to `main`.** If asked to commit work and the current branch is `main`, stop
   and say so rather than committing.
2. **Never push to `upstream`.** Not even a branch. It is read-only.
3. **Never force-push** `main` or `lsvr-main`. Force-pushing your own unshared `feature/*`
   branch is fine.
4. **Never rewrite history on `lsvr-main`** — no rebase, no `--amend` on pushed commits.
   We merge, we don't rebase (see below).
5. **Never edit `LICENSE`** or remove upstream's copyright notice. MIT obliges us to keep it.
6. **Don't reformat, re-style, or "tidy" upstream files.** Whitespace-only changes to their
   code turn every future merge into a conflict. Match surrounding style exactly; leave the
   rest of the file alone.
7. **Ask before adding a third-party dependency.** Each one is a new merge surface and a new
   thing to code-sign.

## When asked to pull in changes from the parent repo

Trigger phrases: "pull in main", "sync with upstream", "get the latest from the parent repo",
"update from robbietilton", "merge upstream".

Run exactly this, in order:

```bash
# 1. Make sure our work is safe first
git status                          # must be clean; if not, stop and ask

# 2. Mirror upstream into main
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main

# 3. Bring it into our branch — the only step that can conflict
git switch lsvr-main
git merge main
```

Then report back with:

- how many upstream commits came in, and a one-line summary of each
  (`git log --oneline main@{1}..main`)
- whether the merge was clean
- anything in the incoming changes that touches files we've modified

**If `git merge --ff-only upstream/main` fails:** something was committed to `main` by
mistake. Do not use a regular merge to force it through. Stop, report it, and propose
moving the stray commits onto `lsvr-main` instead.

**If `git merge main` conflicts:** see the conflict guide below. Do not `git checkout --theirs`
or `--ours` wholesale on source files — read both sides and resolve deliberately.

**After any sync, always:**

```bash
xcodebuild -project Compositor.xcodeproj -scheme Compositor -destination 'platform=macOS' build
xcodebuild -project Compositor.xcodeproj -scheme Compositor -destination 'platform=macOS' test
```

A merge that compiles is not a merge that works. Flag explicitly that the 360/stereo features
need a manual smoke test in the running app, and don't call the sync done until Matt confirms.

## Resolving `project.pbxproj` conflicts

`Compositor.xcodeproj/project.pbxproj` is machine-generated and conflicts often. Guidance:

- Prefer **keeping both sides** — their added file references *and* ours. A conflict here is
  almost always "we both added files," not a genuine disagreement.
- After resolving, **open the project in Xcode to confirm it loads** before committing.
  A syntactically plausible but invalid pbxproj will fail in ways the compiler won't catch.
- If resolution gets hairy, the reliable escape hatch is: take upstream's version of the file
  wholesale (`git checkout --theirs -- Compositor.xcodeproj/project.pbxproj`), then re-add our
  files through Xcode's UI. Tedious, never wrong.
- Do **not** add `*.pbxproj merge=union` to `.gitattributes`. It reduces manual work but can
  silently produce a corrupt project file.

## Where our code goes

Keep our additions isolated so upstream refactors don't collide with them:

- New stereo/360 code lives under `Compositor/Stereo360/`.
- Heavy self-contained logic (projection math, disparity, format conversion) belongs in a
  local Swift package under `Packages/` rather than in the app target — that keeps it out of
  `project.pbxproj` entirely.
- In upstream's existing files, add the **smallest possible hook**: one tool registration, one
  menu item, one call site. If a change needs more than a few lines inside their file, propose
  a wrapper or extension in our own file instead and flag the tradeoff.
- Swift `extension`s in our own files are strongly preferred over editing their types in place.

## Contributing fixes upstream

Genuine bug fixes and general improvements should go upstream — every accepted fix is one less
thing in our permanent merge diff. Stereo/360 features do not go upstream.

Branch from pristine upstream so the PR doesn't drag our features along:

```bash
git fetch upstream
git switch -c fix/short-description upstream/main
# ...just that fix...
git push -u origin fix/short-description
```

There is no CONTRIBUTING file and the maintainer is a single person. **Open an issue describing
the problem and ask whether they'd take a PR before writing one.** Draft the issue or PR text
for Matt to review; do not open or comment on anything in the upstream repo autonomously.

## Commits

- Conventional prefixes: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`.
- Subject line in the imperative, under ~72 chars.
- One logical change per commit. Don't bundle a sync with feature work.
- Never mention AI assistance or add co-author trailers.

## Fork-specific settings — do not "fix" these to match upstream

These intentionally diverge. If a merge reverts them, restore our values:

- **Bundle identifier** — ours, not upstream's, or macOS treats the two apps as the same app.
- **`appcast.xml`** — must point at our update feed. Pointing at upstream's would serve our
  users upstream's builds.
- **App name / icon / `Config/`** signing identity — Light Sail VR's, not theirs.

## When to stop and ask

- The working tree is dirty and an operation would discard changes.
- A merge conflict is in logic you can't confidently resolve — a wrong resolution here is
  worse than a delay.
- Upstream has renamed, moved, or deleted a file we've modified or hooked into.
- A change would require substantially rewriting an upstream file.
- Anything involving code signing, notarization, `scripts/release.sh`, or publishing a build.
