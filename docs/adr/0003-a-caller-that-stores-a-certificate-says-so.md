# ADR-0003: A caller that stores a certificate says so

* Status: Accepted (2026-12-31)
* Date: 2026-12-31
* Related: ADR-0002 (signing assets are imported, not minted), pour-amour ADR-0068,
  sdhanbit-mobile ADR 0043

## Context
ADR-0002 switched between manual and automatic signing on **the presence of the
`APPLE_DISTRIBUTION_CERT_P12` secret**. That was deliberate: callers with no certificate kept
working untouched when the `v1` tag moved, which is what made moving it safe for three apps at
once.

The flaw is that *absent* and *lost* are the same state.

An attempt to promote the certificate and its password to `saem-consulting` organisation secrets
demonstrated it. The secrets were created, scoped to the two repositories that have provisioning
profiles, and listed correctly:

```
APPLE_DISTRIBUTION_CERT_P12       SELECTED -> pour-amour, sdhanbit-mobile
APPLE_DISTRIBUTION_CERT_PASSWORD  SELECTED -> pour-amour, sdhanbit-mobile
```

**Organisation secrets are not available to private repositories on the GitHub Free plan.** All
three app repositories are private; `saem-consulting` is on `free`. The REST API accepts the
secret and accepts the repository scoping, and the workflow then reads nothing. With the
environment-level copies deleted — correctly, since an environment secret shadows an
organisation one — pour-amour build 115 signed automatically, archived with
`-allowProvisioningUpdates`, minted `Apple Development: Created via API`, uploaded to TestFlight,
and went **green**.

One orphaned certificate, and the only signal was a line in a passing log.

## Decision
A caller that keeps a stored certificate declares it: **`require-stored-signing: true`**. When
it is set and `APPLE_DISTRIBUTION_CERT_P12` is empty, the job fails at `Import the signing
assets` rather than falling back. The error names the three ways the secret can be present but
unreadable — a deleted secret, an environment the job does not name, an organisation secret a
private repository on the Free plan cannot see.

The presence switch stays. The input does not choose the signing mode; it says which outcomes
are acceptable. `sax-tutor` calls this workflow with no certificate and no profile, so it leaves
the input off and keeps automatic signing.

Default `false`, so adding it breaks no caller.

## Consequences
* **pour-amour and sdhanbit-mobile set it**; `sax-tutor` does not. A fourth app that stores a
  certificate must remember to, which is the same class of omission this guards against — but a
  forgotten input is one app silently minting, where a forgotten `v1` pin was three.
* **Organisation secrets are not available for consolidation** while these repositories are
  private on Free. The duplication of the `.p12` across two repositories is not untidiness to be
  cleaned up later; it is the only mechanism the plan offers. sdhanbit-mobile ADR 0043 listed
  promotion under "Not decided here" as though it were merely pending. It is not pending, it is
  unavailable, and that ADR is amended to say so.
* **The guard cannot be proven by a green build**, only by a red one. It was verified by
  dispatching pour-amour with the secret present (passes, signs manually) — the failing half is
  asserted from the script, not from a run, because provoking it means deleting the secret
  again.
* **`sax-tutor` remains on the design ADR-0002 calls defective.** It has an App Store Connect
  key and no profile, so each of its signed builds spends a certificate from the same
  per-membership cap that broke the other two apps. It needs its own App Store profile and a
  copy of the certificate; until then its TestFlight runs are the remaining drain.

## Not decided here
* **Whether `sax-tutor` gets a profile**, which is the last step to taking the whole membership
  off minted certificates.
* **An expiry watchdog.** Both stored assets expire 2027-12-31 and nothing renews them. The
  per-run `::notice::` from ADR-0002 is still the only warning, and it is only read by whoever
  opens the run.
