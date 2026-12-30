# mobile-ci

Shared GitHub Actions workflows for the Flutter mobile apps:
[pour-amour](https://github.com/saem-consulting/pour-amour),
[sax-tutor](https://github.com/sangyum/sax-tutor) and
[sdhanbit-mobile](https://github.com/saem-consulting/sdhanbit-mobile).

An improvement found while releasing one app used to be ported by hand to the other two, or
more often not ported at all. The build lives here once, and each app keeps only the handful of
facts that actually differ between them.

**This repository is public on purpose.** A private repository's reusable workflows can only be
called by repositories owned by the same user or organisation, and these apps span two owners
(`sangyum` and `saem-consulting`). There are no secrets here — only YAML. Every credential stays
in the app repository and is passed in at call time.

## Workflows

| Workflow | What it does |
|---|---|
| `.github/workflows/flutter-android-release.yml` | Android APK + App Bundle, signature verification, GitHub Release, optional Google Play upload |
| `.github/workflows/flutter-ios-release.yml` | iOS unsigned compile check, or archive, export and TestFlight upload |

## Use it

```yaml
jobs:
  android:
    uses: saem-consulting/mobile-ci/.github/workflows/flutter-android-release.yml@v1
    permissions:
      contents: write
      actions: read
    with:
      artifact-name: sax-tutor
      flutter-version: "3.50.0"
      package-name: com.saemconsulting.saxtutor
      play-track: ${{ inputs.play_track }}
    secrets: inherit
```

Every input is documented in the workflow itself. `secrets: inherit` passes the app repository's
secrets through; the workflow reads `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`,
`ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` and `PLAY_SERVICE_ACCOUNT_JSON`.

## Release notes are the caller's

Each app writes its notes in its own shape — `<ko-KR>` section tags, a plain file that *is* the
store text, a long document with the store text between `WHATS_NEW` markers — so this repository
renders nothing. The caller passes `release-notes` already in the form Play's API wants and it is
forwarded as supplied; `release-body` is written into the GitHub Release as it stands. The only
thing checked here is that the array parses, because a malformed one would otherwise surface
after the build rather than before it.

## Versioning

Callers pin a tag, never `main`:

```
uses: saem-consulting/mobile-ci/.github/workflows/flutter-android-release.yml@v1
```

`v1` is a moving major tag: backwards-compatible changes move it, so every app picks them up on
its next release with no change of its own. A breaking change — a new required input, a removed
one, a changed default — gets `v2`, and each app moves when it is ready. Tag `v1.1.0` and friends
exist for pinning exactly; move `v1` with `git tag -f v1 && git push -f origin v1`.

Roll a change out to one app first by pointing that app at the commit or a pre-release tag, and
move `v1` once it has built green.

## Checks

`.github/workflows/lint.yml` runs [actionlint](https://github.com/rhysd/actionlint) over every
workflow here, which also shellchecks the embedded `run:` scripts. Run it locally with
`actionlint`.
