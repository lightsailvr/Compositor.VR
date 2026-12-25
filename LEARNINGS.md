# LEARNINGS

Running log of pitfalls, gotchas, and hard-won details for this fork.

**Convention:** append new entries under the right section with a date. Don't delete entries
that turned out to be wrong — mark them `~~struck through~~` with a note, so we don't
rediscover the same dead end.

---

## Fork and Git

### `main` is not ours — don't commit to it
`main` exists only to mirror `upstream/main`. Committing to it breaks the `--ff-only`
guarantee and turns every future sync into a conflict-resolution session. Our work goes on
`lsvr-main`. If you find yourself on `main` with changes, move them:

```bash
git stash
git switch lsvr-main
git stash pop
```

### Merge, don't rebase
Most online advice says rebase — that advice is for short-lived branches you're about to
submit as a PR. For a long-lived fork, rebasing rewrites history on every sync and you
re-resolve the same conflicts over and over. Merging resolves each conflict once, permanently.

### `--ff-only` is a canary, not an obstacle
If `git merge --ff-only upstream/main` fails, that's the guardrail catching a real mistake
(something got committed to `main`). Don't work around it with a plain `git merge`.

### GitHub's "Sync fork" button only works because `main` is pristine
The web UI button works when your `main` hasn't diverged. It's a valid shortcut for step 2 of
the sync, but you still have to do `git merge main` into `lsvr-main` locally.

### Watch upstream for releases
Watch → Custom → Releases on the upstream repo. Otherwise you find out about fixes months
late, having already worked around the same bug.

### Every upstream fix we contribute is one less thing in our merge diff
Selfish reason to be a good open-source citizen. General bug fixes go upstream; stereo/360
features stay here.

---

## Xcode and the project file

### `project.pbxproj` is the main source of merge pain
It's one giant machine-generated file listing every source file. Both sides adding files =
conflict. Mitigations, in order of effectiveness:
1. Keep our code in its own folders (`Compositor/Stereo360/`, `Packages/`).
2. Use Xcode's file-system-synchronized folders where possible — contents get picked up
   automatically instead of being enumerated in the pbxproj, which mostly removes the problem.
   Worth checking whether upstream already uses these.
3. Put heavy self-contained logic in a local Swift package — it never touches the pbxproj.

### Don't use `merge=union` on pbxproj
Commonly recommended, and it does cut manual work, but it can silently produce an invalid
project file that won't open. Not worth it.

### Always open the project in Xcode after resolving a pbxproj conflict
A resolved-looking pbxproj can still be structurally invalid. `xcodebuild` may or may not
catch it; Xcode will.

### Whitespace changes to upstream files are a self-inflicted wound
Reformatting or re-styling their code creates conflicts on every subsequent merge, forever,
for zero benefit. Match surrounding style; leave the rest alone.

### Prefer extensions over editing their types
Swift extensions in our own files give us the same reach with none of the merge surface.

---

## Shipping and distribution

### `appcast.xml` must point at our feed
This drives Sparkle auto-updates. Left pointing at upstream, our users get served upstream's
builds — which would silently replace our app with theirs.

### Bundle identifier must differ from upstream's
Otherwise macOS treats our build and theirs as the same app: shared preferences, shared
container, and installing one clobbers the other.

### `release.sh` needs credentials that live outside the repo
A Developer ID Application cert in the login keychain, notarization credentials stored via
`xcrun notarytool store-credentials`, and `create-dmg` from Homebrew. If a release fails, check
these before debugging the script.

### MIT obligations are minimal but real
Keep the `LICENSE` file and upstream's copyright notice. We can ship commercially, keep changes
private, and relicense our own additions. Adding our copyright line alongside theirs is the
correct move. A "forked from Compositor" note in the README is etiquette, not obligation.

---

## 360° / stereo, against a 2D compositor's assumptions

Compositor was built for flat photographs. These are the places its assumptions break on
equirectangular and stereo material — things to handle explicitly in our tooling rather than
discover in a finished shot.

### Nothing wraps at the seam
Brush strokes, gaussian/motion blur, clone stamp, content-aware fill, gradients — all of them
treat the left and right edges as hard boundaries. Any operation near ±180° will produce a
visible seam unless we wrap the sample. This is the single biggest source of "looks fine on the
monitor, obvious in the headset."

### Pixel-uniform operations aren't angle-uniform
A fixed-radius brush or blur covers a tiny solid angle at the equator and a huge one near the
poles. Retouching that looks consistent in the flat image will look wildly inconsistent in the
headset. Any radius we expose should have an option to be specified in degrees.

### Linear transforms are wrong in equirect space
Move, scale, and rotate on an equirect layer are not rigid motions on the sphere. Rotating a
360 image means rotating the sphere and re-projecting, not rotating the rectangle.

### Cropping invalidates the projection
Once you crop an equirect frame, the remaining pixels no longer map to the angles the format
implies. Crop needs to either be blocked or re-derive the projection metadata.

### Stereo edits must be disparity-aware, not mirrored
Applying the same 2D edit at the same pixel coordinates in both eyes puts the correction at the
wrong depth — it will float or sink relative to the object it's fixing. Retouching has to
follow disparity per-object.

### Verify in a headset, not on a monitor
Seams, depth errors, and pole distortion are close to invisible in a flat preview and immediately
obvious in a headset. A monitor check is necessary but never sufficient.

---

## Open questions

- Does upstream's project already use file-system-synchronized folders? (Determines how much
  pbxproj pain we're in for.)
- Where are the cleanest hook points in the layer/transform system for equirect-aware
  operations?
- Does the layer model carry enough metadata to tag a layer as equirect / stereo pair, or does
  that need adding?
