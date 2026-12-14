# RECOVERY.md — key-loss / compromise drill (Infans)

What happens if the Android signing key or a registry account is lost,
compromised, or used to publish something we didn't build.

## Current key facts

| What | Value |
|---|---|
| APK signing key | `infans-release.jks` (PKCS12, RSA 4096, alias `infans`) |
| Certificate SHA-256 | `F1:B7:CB:C1:49:67:56:77:F5:27:83:73:75:B2:4B:82:83:E8:E9:44:EF:0B:EC:46:C1:09:92:B8:0F:32:CE:90` |
| Valid | 2026-08-23 → 2054-01-08 |
| Where the keystore lives | Build box, `keystore.properties` — **known weak point; moving off-box (per-release bunker-style signing) is planned** |
| Out-of-band anchor | Signed Nostr note from Turkey's **personal** npub `npub1s3n9pc7…` — **LIVE**: event `000000363ba28887283eb493063304f7e5192694f2eb8d5f4c84d3893e9f4372` (kind 1, pinned 2026-12-14, `wss://relay.nostr.build/`) |
| Registry | Zapstore (third-party; carries Infans only) |

## Why this file exists

Zapstore clients pin the APK certificate SHA-256 above. Whoever holds
`infans-release.jks` can push updates that every installed client accepts
without asking. The keystore currently lives on the same machine that builds
untrusted upstream code daily — the single biggest open risk in this repo.

## What each client sees if a bad update ships

- **Zapstore:** an APK signed with a DIFFERENT certificate is refused
  outright ("signature mismatch") — clients are safe, but the listing goes
  dead until rotation completes.
- **An APK signed with the CORRECT certificate** (i.e. the key was stolen,
  not lost): every client takes it silently. This is the case the
  out-of-band anchor exists for.

## The rotation drill

**Trigger:** keystore compromised, lost, or deliberately retired.

1. **Draft, don't rush.** Generate a successor keystore. Do NOT publish an
   update signed with it immediately.
2. **Anchor first.** Turkey signs a Nostr event from the personal npub
   stating: old cert SHA-256, successor cert SHA-256, reason (one
   sentence). The event id + text also land in an issue here so both places
   agree.
3. **Publish with explicit reinstall instruction.** Android refuses
   upgrades across certificates: every user must **uninstall, then
   reinstall** manually. Release notes must say this in the first line —
   with the data-loss scope documented (what survives: nothing in-app that
   isn't backed up via the kind-30078 backup/sync events; Nostr backup
   data is recoverable by re-pairing).
4. **Update Zapstore listing** to the new APK; announcement repeats the
   fingerprint.
5. **Shout.** Post the rotation in any channel where Infans was shared.

A verifier's rule: a new cert fingerprint is valid only if it appears BOTH
in the release notes AND in the signed anchor event from the personal npub.
If they disagree, stop and ask publicly.

## Successor key (pre-committed escape hatch)

Not yet done. Plan: generate the successor keystore while nothing is wrong,
publish current + successor cert fingerprints together in the anchor note,
hold the successor off-box. Rotation then reduces to publishing a
successor-signed release and letting clients compare against the
pre-committed fingerprint.

## Who vouches

- Primary: Turkey (personal npub, the anchor note).
- The anchor is NEVER posted by automation (Turkbot never publishes it; the
  owner posts it personally). Until a second operator exists, the personal
  npub is the single second place.
