# Fork Features Registry

This file tracks fork-specific changes, accepted design decisions, and upstream features that must be reused rather than reimplemented.

Last reviewed: 2026-12-22  
Fork baseline: `master`  
Upstream: `NullCoreDeveloper/v2whitelist`  
Synchronized upstream commit: `b095c568f53f16b7a9da395b9ca48d16c44690c8`

## Maintenance rules

1. Upstream is the source of truth for upstream functionality.
2. Before each upstream update, compare commits and touched files. Classify changes as upstream-only, fork-only, both-modified, or unchanged.
3. Reuse upstream implementations; do not independently maintain duplicates.
4. Keep fork-only features isolated, with narrow integration points, focused commits, and tests.
5. Update this registry in the same change that adds, changes, ports, or removes a fork feature.
6. Avoid rewriting upstream service, routing, DNS, or native-core code when a narrower adapter is possible.
7. Keep Android platform behavior in Android adapters; keep policy logic platform-independent where practical.
8. A successful proxy/core probe is not proof that Android TUN captures application traffic.
9. Do not claim leak-free operation unless each relevant path has independent evidence.
10. Never merge a PR or change the default branch without explicit repository-owner approval.

## Current baseline

| Item | State |
|---|---|
| Fork `master` | `b095c568` |
| Upstream `master` | `b095c568` |
| Fork/upstream divergence | None at baseline |
| Gemini diagnostics branch | `gemini-diagnostics` |
| Gemini diagnostics PR | [#1](https://github.com/Thefly696/v2whitelist/pull/1), draft/open |
| Diagnostics branch HEAD | `50c13270273a4bcc37a99fcdaf979903800073c9` |
| Android APK CI | Passed on diagnostics branch |
| Full CI | Not green; see [Android CI](https://github.com/Thefly696/v2whitelist/actions/runs/51051556162) and [multiplatform CI](https://github.com/Thefly696/v2whitelist/actions/runs/51051544126) |

## Feature registry

### Gemini anti-abuse response scanning

- **Status:** Implemented on `gemini-diagnostics`; pending review in draft PR #1. Not part of `master`.
- **Purpose:** Continue reading Gemini service-check responses after the region marker so later CAPTCHA/anti-abuse signals are not missed; evaluate inner status markers without treating a region marker as early success.
- **Files:**
  - `V2rayNG/core/domain/src/androidMain/kotlin/com/kiktor/v2whitelist/core/domain/servicecheck/PlatformServiceCheck.android.kt`
  - `V2rayNG/core/domain/src/desktopMain/kotlin/com/kiktor/v2whitelist/core/domain/servicecheck/PlatformServiceCheck.desktop.kt`
  - `V2rayNG/core/domain/src/desktopTest/kotlin/com/kiktor/v2whitelist/core/domain/servicecheck/GeminiCheckDesktopTest.kt`
  - `v2w-core/servicecheck.go`
  - `v2w-core/servicecheck_test.go`
- **Implementation commits:**
  - `651e2e5d58229177b9b82d225cbf3181ae0af9ef` — main implementation.
  - `1b1df4245f47962504d84ebb6b208a1c6d86d702` — prioritize inner HTTP error markers.
  - `d57f33271133fac98fc216990c7f254edad2ce09` — fix streaming test response length.
  - `50c13270273a4bcc37a99fcdaf979903800073c9` — merge upstream baseline into feature branch.
- **Upstream status:** No equivalent implementation identified in the current review; recheck before future porting.
- **Tests:** Go core tests passed; Android APK build passed. KMP/Desktop/Android unit-test workflow step failed; exact failing Gradle task/assertion still needs log-level diagnosis. Windows desktop packaging failed while downloading Xray Core; macOS job was cancelled.
- **Porting rule:** Keep Android and Desktop implementations behaviorally aligned and retain regression tests for late anti-abuse signals and inner non-200 markers.

### Traffic Protection Audit

- **Status:** Accepted design; not implemented.
- **Purpose:** Report whether actual Android traffic paths comply with the selected VPN policy, distinguishing intentional bypasses, confirmed leaks, and inconclusive checks.
- **Architecture:**
  - `core:model`: report types, check states, and a serializable VPN policy plan.
  - `core:domain`: platform-independent policy evaluation and status aggregation.
  - `app/security/audit`: Android adapters, effective VPN configuration inspection, probe lifecycle, and report integration.
- **Single source of truth:** One `VpnPolicyPlan` must drive both `VpnService.Builder` configuration and audit evaluation. Do not independently reconstruct routes, DNS, or per-app exclusions in the audit.
- **Coverage:** effective IPv4/IPv6 routes, DNS policy, per-app allow/deny rules, LAN bypass, domain Proxy/Direct/Block policy, UDP reachability, VPN service state, internal killswitch hold, and Android Always-on/Lockdown state where available.
- **Probe separation:** Distinguish proxy-egress checks from true Android TUN-capture checks. A core delay or exit-IP probe is not proof of TUN capture.
- **Statuses:** `PASS`, `WARNING`, `LEAK_CONFIRMED`, `INCONCLUSIVE`, `NOT_APPLICABLE`. Timeouts and unavailable probes must not be reported as confirmed leaks or proof of safety.
- **Safety:** Do not automatically enable Android Lockdown or change routing policy. Do not trigger a killswitch solely because a check is inconclusive.
- **Tests:** Pure policy tests first, then Android integration tests and real-device validation.

### Dedicated TUN test companion APK

- **Status:** Accepted design decision; not implemented.
- **Purpose:** Verify actual traffic capture through Android `VpnService` using a process with a UID distinct from the VPN application.
- **Reason:** The VPN application's own package is excluded from its TUN configuration. Testing from that package can bypass the tunnel by design and cannot independently prove TUN capture.
- **Constraints:**
  - Separate package/application UID.
  - No VPN service of its own; it acts only as a probe client.
  - Explicitly included by the VPN policy under test.
  - Minimal permissions and no privileged access.
  - Debug/internal distribution initially; do not silently bundle or launch in production.
  - Probe HTTP, DNS with a unique nonce, and controlled UDP against endpoints whose observed source/path can be verified.
  - Minimize collection and retention of real user IP addresses.
- **Integration:** Keep the companion independent of the VPN app's native Xray process. Do not change native socket protection or the VPN app's self-exclusion merely to make the test work.
- **Validation:** Confirm companion package UID and effective VPN inclusion on-device. A test app that is itself excluded produces invalid results.

## Upstream features to reuse

### ExternalVpnGuard

- **Status:** Upstream feature present in synchronized baseline.
- **Upstream commit:** `5535d8b2b632a21dcc9964de14839386d438887a`.
- **Purpose:** Guard selected operations when an external/system VPN carries traffic; abort protected operations when that external VPN disappears.
- **Boundary:** This is not the Traffic Protection Audit. It does not independently prove that this app's own TUN captures IPv4, IPv6, DNS, or UDP, and it does not replace the dedicated test APK.
- **Porting rule:** Preserve and update the upstream implementation through upstream sync. Do not create a fork-side duplicate.

## Existing fork behavior requiring provenance review

The repository contains additional V2W scanner/core integration and VPN lifecycle behavior, including the internal killswitch-hold/recovery path. Their complete origin and upstream divergence have not yet been audited against the synchronized baseline, so they are not classified here as newly implemented fork-only features.

Before modifying them:
1. Compare exact files and introducing commits against upstream.
2. Record the first fork-specific commit and relevant tests.
3. Classify behavior as upstream, fork-only, or shared/modified.
4. Add a focused regression test before refactoring.

## Suggested commit boundaries for the audit

1. `traffic-audit-model`
2. `traffic-audit-policy`
3. `traffic-audit-android-adapter`
4. `traffic-audit-companion-app`
5. `traffic-audit-http-dns-probes`
6. `traffic-audit-udp-probe`
7. `traffic-audit-report-ui`

Avoid one large patch. Keep changes to `V2RayVpnService`, `V2RayServiceManager`, `SettingsManager`, `AppConfig`, and native bindings as small as possible.

## Upstream update checklist

- [ ] Fetch latest upstream default branch and record its commit.
- [ ] Compare upstream and fork; inspect changed files, not only commit counts.
- [ ] Classify each changed file: upstream-only, fork-only, both-modified, unchanged.
- [ ] Reuse upstream features and remove obsolete duplicates only after verifying behavior.
- [ ] Rebase/merge fork-only branches onto the updated baseline without rewriting protected/default branches.
- [ ] Run Go tests, KMP/Desktop tests, Android unit tests, lint, and APK build.
- [ ] Validate TUN, IPv4/IPv6, DNS, UDP, and killswitch behavior on a real Android device.
- [ ] Update this registry with commits, files, tests, and upstream status.
- [ ] Keep PRs open until explicitly approved for merge.
