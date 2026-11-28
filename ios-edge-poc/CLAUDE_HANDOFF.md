# Claude Code handoff — REMIND ME Edge Proof

You are reviewing a small native iPhone proof-of-concept, not the production reminder PWA.

Repository: https://github.com/saud4zayed/remind-me-pwa
Branch: `edge-poc`. All edits MUST stay on this branch and inside `ios-edge-poc/` and its dedicated GitHub Actions workflow.
Do not touch main, the live Cloudflare Worker, or any other projects.

**Goal**: validate that our build/sign/install pathway is simple and safe, and assess whether custom horizontal swipe and tap callbacks embedded in `AVPictureInPictureVideoCallViewController` can fire when over the Home Screen of a stock iPhone running iOS 18.2.

**Non-goals**: don't build dashboard, voice engine, calendar syncing, or a full app until the PiP touch prerequisite is proven.

Review steps:
1. Inspect `ios-edge-poc/EdgeProof/EdgeApp.swift`, `project.yml`, `Info.plist`, `.github/workflows/edge-poc-build.yml`, and `START-HERE-AR.md`.
2. Examine public-API compatibility, UI lifecycle, gesture logging, signing limitations, no real video call source, Apple policy risk and possible background-mode pitfalls.
3. Verify GitHub Actions produces both unsigned simulator and unsigned iPhone IPA. **Compilation does not establish Home Screen interactivity**.
4. Present the simplest free Windows/Mac signing path using Sideloadly without entering Apple credentials into code, chat or CI.
5. Record exactly what evidence a physical-device test will need; log `PIP SWIPE` or `PIP BUTTON` custom events, not system PiP window moving/stashing.
6. Report issues with severity and apply only safe, narrow corrections after checks. State NO-GO if a public API cannot support the gesture.

Apple notes that video-call PiP content is not interactive:
https://developer.apple.com/documentation/avkit/avpictureinpicturevideocallviewcontroller

No promises of bypassing iOS restrictions. No private APIs, jailbreak, stolen certificates, or App Store compliance claims.
