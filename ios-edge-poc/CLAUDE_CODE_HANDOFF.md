# Claude Code — REMIND ME iOS Edge Proof 0.1: final audit only

## User goal
The user wants a sleeping *custom* edge tab on an ordinary iPhone running iOS 18.2, visible over Home and other apps. Pull once for two reminders; pull again for small live voice capture, transcript, summarized appointment and confirm, then retract. The user does NOT accept Apple AssistiveTouch, a Widget, or an imitation as equivalent. Do not redesign the main app.

## Existing state; use it rather than restarting
- Repository: `saud4zayed/remind-me-pwa`
- Work ONLY on `edge-poc`; do not change `main`, the Cloudflare PWA, or any other repositories.
- Native test source: `ios-edge-poc/EdgeProof/EdgeApp.swift`
- XcodeGen project: `ios-edge-poc/project.yml`
- CI: `.github/workflows/edge-poc-build.yml`
- Simple install for iOS 18.2: `ios-edge-poc/INSTALL-AR.md`
- Releases: `edge-proof-0.1-unsigned` if successfully published. Fallback: latest successful CI Artifact `EdgeProof-UNSIGNED-iPhone-IPA`.
- Repo may change concurrently. Inspect the latest HEAD and read current files before editing; never force-push or overwrite newer work.

## Safety & technical facts
1. Apple explicitly states that content inside `AVPictureInPictureVideoCallViewController` does not receive touch input. A displayed PiP rectangle does not prove a custom swipe, custom microphone button or custom Confirm works over Home. See https://developer.apple.com/documentation/avkit/adopting-picture-in-picture-for-video-calls .
2. This PoC is a RESEARCH BUILD, not a real video-call app; audio, reminders and confirmation are simulations. Because the content source is not an actual video call, `isPictureInPicturePossible` or PiP start could also fail on a stock device. If it does, record **INCONCLUSIVE**, not that touches were tested.
3. A successful macOS CI build proves only compilation. It does NOT prove background PiP persistence or touch delivery. Do not call it a functional overlay.
4. No jailbreak, private SpringBoard APIs, fake entitlements, silent audio loops, or App Review workarounds. Do not seek or log Apple ID credentials, OTPs, signing certificates or provisioning profiles. Never upload credentials to GitHub.
5. Distribution: unsigned iPhone IPA must be signed on a user's computer with a free Apple ID via Sideloadly. Free provisioning typically expires after 7 days; iOS 18.2 may require Developer Mode/Trust. Do not promise permanently free one-click installation from Safari.
6. If another process changed the branch, preserve and reconcile it.

## What to do (smallest useful scope)
- Inspect the existing Swift source, instructions and CI and report any actual syntax, lifecycle, background-suspension, log-retention, PiP-eligibility, or device-signing problems.
- Verify that the built app has persistent logs, an easy user-initiated copy/share action, and that errors are labelled. Do NOT replace a working implementation merely for styling.
- Verify the GitHub Actions result and whether the release has a real downloadable `.ipa` asset. The release is unsigned; clearly label it.
- Preserve this user-visible success rubric:
  * `IN APP SWIPE` = only in-app gestures work.
  * `PIP STARTED` = PiP launched; it does not imply custom gestures work.
  * `PIP SWIPE` or `PIP BUTTON` observed after interaction on Home = necessary (not by itself sufficient) evidence for custom gestures.
  * PiP cannot start / no device installation = inconclusive.
- Suggest installation in the fewest simple Arabic actions for Windows/macOS. Avoid AltStore steps; prefer Sideloadly for this one test. Do not install anything on behalf of the user without device availability and consent.
- Rebuild and show the exact run URL if and only if you edit Swift/CI. Never edit production `main`.

## Final answer should report
- What was actually changed, if anything; exact GitHub links.
- CI status and any limitations of unsigned IPA.
- One concise step user must perform next.
- GO/NO-GO on a **global interactive** Sleeping Edge, grounded in Apple documentation and physical test logs (if any). No invented physical-device results.
