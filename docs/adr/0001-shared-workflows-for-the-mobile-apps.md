# ADR-0001: Shared workflows for the mobile apps

* Status: Accepted (2026-12-30)
* Date: 2026-12-30
* Related: pour-amour ADR-0062, sax-tutor ADR-0047, sdhanbit ADR 0042 (each app's adoption)

## Context
Three Flutter apps — pour-amour, sax-tutor, sdhanbit-mobile — each build Android and iOS release
artefacts on GitHub Actions, and each had its own `android.yml`, `ios.yml` and `ci.yml`. The
Android workflows were 392, 143 and 320 lines of substantially the same twelve steps. An
improvement found while releasing one app was ported to the others by hand, or not at all, and
the drift was visible:

| | pour-amour | sax-tutor | sdhanbit |
|---|---|---|---|
| `FLUTTER_VERSION` | 3.50.1 | 3.50.0 | 3.50.0 |
| Java | 17 | 25 | 25 |
| Debug-signed build (`signed = false`) | yes | no | no |
| Google Play upload | yes | no | yes |
| Certificate gate | warns until set | hard | hard |
| Manifest audit (implied features, INTERNET, AD_ID) | yes | no | no |
| Step summary | no | no | yes |

Three ways to share them were considered:

1. **Reusable workflows** — one definition, called by each app.
2. **A template repository plus a sync bot** opening PRs that copy the files into each app. Keeps
   everything private, but the result is still three copies that have to be kept converging.
3. **Leave it alone** and keep porting by hand.

The apps span two owners: `sangyum/sax-tutor` and the `saem-consulting` organisation. A private
repository's reusable workflows can only be called by repositories owned by the same user or
organisation, and `uses:` resolves with the calling run's `GITHUB_TOKEN` — a PAT cannot be
substituted. So sharing across the two owners needs either a public workflow repository or
sax-tutor moved into the organisation.

## Decision
* **Reusable workflows in a public `saem-consulting/mobile-ci`.** The repository holds YAML and
  nothing else; every credential stays in the app repository and is passed at call time with
  `secrets: inherit`. Public is what lets both owners call it, and moving sax-tutor into the
  organisation was the alternative — rejected as a bigger change than the problem.
* **The superset, selected by input.** Nothing any app does today is dropped: `signed`,
  `play-track`, the certificate gate, the manifest audit and the step summary are all there, each
  off or permissive by default so adopting the workflow changes no app's behaviour. The three
  apps keep differing where they genuinely differ (Flutter version, Java, application id) and
  stop differing where they only drifted.
* **Every caller is Play-capable.** `package-name` is required of every app rather than only of
  the ones uploading today: an app that cannot reach a testing track is a gap to close, not a
  configuration to support. `play-track` still defaults to `none`, so publishing stays a
  deliberate choice at dispatch rather than a consequence of pressing Run workflow.
* **Release notes stay with the app.** Each app writes its notes in its own shape, and the first
  attempt at a shared renderer had to grow three formats to fit. The caller renders its own and
  passes `release-notes` in the form Play's API wants; this repository forwards it as supplied
  and only checks that the array parses, so a malformed one fails before the build rather than
  after it.
* **Callers pin a moving major tag, `@v1`.** Compatible changes move `v1` and reach every app on
  its next release; a breaking change gets `v2` and each app moves when it is ready. A change can
  be proven on one app by pointing it at a commit before `v1` moves.
* **Android first, then iOS.** Both are now here. The `ci.yml` files stay as they are: those
  genuinely differ, one running a fourteen-package matrix and two deploying a service.
* **iOS builds on `xcode-27` everywhere.** sax-tutor already did, and its TestFlight upload on
  that image is proven (run 51667314732, 2026-12-24); the other two were on `macos-latest`, which
  is macOS 26 and will not gain Xcode 27, and pour-amour's workflow carried a note that it would
  have to be pinned forward before April 2027 for Apple's ITMS-90725. Standardising on `xcode-27`
  is that pinning, done once.
* **The iOS tests move to Linux.** sax-tutor ran `flutter test` on the macOS runner, which bills
  at ten times the Linux rate; it now uses the same `ci-check`/`app-test` pair as the others, so
  the macOS jobs only build. sdhanbit gains the `ci-check` skip it did not have.

## Consequences
* An improvement is made once. The Play upload, the certificate gate and the manifest audit are
  now available to all three apps instead of one or two.
* A bad change to `v1` can break three release pipelines at once. That is what pinning buys back:
  `v1` only moves after a change has built green on one app.
* The three apps' `ios.yml` fell from 203, 215 and 182 lines to roughly 40 each, and their
  `android.yml` from 392, 143 and 320 lines to roughly 100 each, and what is
  left is the differences — which is the point, and makes a drift like 3.50.1-versus-3.50.0 visible
  as two lines next to each other rather than buried in two 300-line files.
* A reusable workflow cannot see the caller's workflow-level `env`, so `FLUTTER_VERSION` and the
  rest became inputs. Mildly more verbose per caller, and it puts the version where it is read.
* The release-notes rendering is now duplicated three ways rather than once — deliberately, since
  the three shapes were never the same thing. If two apps converge on one shape, the renderer can
  move here then.
* This repository is public. Anyone can read the build, and anyone can call it. Reading it reveals
  no secret, and a stranger calling it spends their own Actions minutes against their own
  repository, not ours.
