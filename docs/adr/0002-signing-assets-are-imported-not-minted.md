# ADR-0002: iOS signing assets are imported, not minted

* Status: Accepted (2026-12-31)
* Date: 2026-12-31
* Related: ADR-0001 (shared workflows), pour-amour ADR-0068 (the caller's side of this)

## Context
`flutter-ios-release.yml` signed by handing `xcodebuild` an App Store Connect API key and
`-allowProvisioningUpdates`, which lets Apple create whatever signing assets the build needs. On
a hosted runner the keychain is empty at the start of every job, so "whatever the build needs" is
**a brand-new certificate, every run**. Apple caps certificates per membership.

The archive asked for a development certificate — the stock Flutter template sets
`CODE_SIGN_IDENTITY[sdk=iphoneos*] = "iPhone Developer"` on the project-level `Release`
configuration — and the export then asked for a distribution one. Two per build, against a cap.

pour-amour hit it. Four consecutive dispatches (builds 108, 109, 111, 112, 2026-12-30 and -31)
failed identically at `Archive`:

```
error: Choose a certificate to revoke. Your account has reached the maximum
       number of certificates.
error: No profiles for 'com.saemconsulting.pouramour' were found ...
```

The second error is a consequence of the first: no certificate, so no profile. No TestFlight
upload had ever succeeded from this workflow — the one green iOS run was dispatched with
`testflight = false`, which skips the job entirely.

Revoking a certificate buys **one** further run. The cap is not the defect; consuming a
certificate per build is.

## Decision
**Import a fixed Apple Distribution certificate and App Store provisioning profile when they are
available, and sign manually with no call to Apple.**

* **Driven by the presence of `APPLE_DISTRIBUTION_CERT_P12`**, not by a new input. A caller that
  has not stored a certificate keeps today's automatic signing exactly as it was, so
  `sdhanbit-mobile` and `hancheck` need no change and no secrets. The other two secrets are
  required only once the first is set, and their absence is a named error rather than a failure
  inside `xcodebuild`.
* **`-allowProvisioningUpdates` is dropped from the archive and the export** on the manual path.
  It is the thing that talks to Apple, and talking to Apple is what the cap punishes.
* **The signing settings are passed on the `xcodebuild` command line**, never committed to a
  caller's `project.pbxproj`. A committed `CODE_SIGN_STYLE = Manual` would break `flutter run`
  for every developer who does not hold the profile.
* **A keychain of its own in `RUNNER_TEMP`**, with a random password, `set-key-partition-list` so
  `codesign` does not prompt, a six-hour lock timeout, and the system keychains kept on the
  search list so the Apple roots still chain. Deleted in an `always()` step beside the API key.
* **The profile's expiry is printed as a `::notice::` on every run.**

## Consequences
* **The signing path no longer degrades with use.** That is the whole point: the previous design
  got slower to fail, not more likely to work.
* **A `.p12` in a secret is a private signing key**, materially worse to leak than the API key it
  displaces — an API key is scoped and revocable from App Store Connect, a signing identity is
  trusted by every device that already installed the app. It lives in the caller's deployment
  environment with the other credentials.
* **Both stored assets expire after a year**, so a design that could not run is traded for one
  that stops on a date. The `::notice::` is the only thing watching; nothing renews.
* **The archive is distribution-signed on the manual path** and development-signed on the
  automatic one. `Verify the IPA is distribution-signed` sits outside the branch precisely so
  both are held to the same end state.
* **The signing settings go in `ios/Flutter/Release.xcconfig`, never on the command line.** An
  `xcodebuild` setting applies to **every target in the graph**, and Flutter's Swift Package
  Manager resource bundles — `wakelock_plus`, `package_info_plus`, `url_launcher_ios` — are not
  signable products: *"does not support provisioning profiles"*. That xcconfig is the Runner
  target's own base configuration and nothing else references it, so the settings reach the app
  and no package. It also outranks the project-level `"iPhone Developer"` the stock template
  sets, which is the setting that asked for a development certificate in the first place. Found
  by a real build, on the first run after this ADR shipped.
* **Proven on 2026-12-31**, pour-amour build 114: manually signed, distribution-verified,
  `UPLOAD SUCCEEDED with no errors`, and **zero** `-allowProvisioningUpdates` in any executed
  command.
* **The `v1` tag has to move** for callers pinned to it to get this, which means every caller
  gets it at once. The secret-presence switch is what makes that safe.

## Not decided here
* **Fastlane match**, which solves this properly and wants a private repository for the encrypted
  assets plus Ruby on the runner. Worth it when a second person needs to sign.
* **Rotation**, and whether the API key can be downgraded from App Manager now that it only
  uploads. Not verified; not worth touching until a build has shipped.
