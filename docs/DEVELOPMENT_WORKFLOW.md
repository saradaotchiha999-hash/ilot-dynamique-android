# Development Workflow (phone only)

**Status:** design. No workflow files exist.

## 1. Branches
- `main`: reviewed and buildable.
- `feature/*`, `fix/*`, `docs/*`: one topic each.
- Claude commits to a branch; the owner reviews and merges.
- Recommended after approval: protect `main` and release tags.

## 2. Routine
1. Give an instruction in chat.
2. Claude creates a branch and commits.
3. Open `https://github.com/saradaotchiha999-hash/ilot-dynamique-android/compare/main...BRANCH?expand=1`.
4. Read the checks; merge if satisfied.
5. To test a change, download the debug APK artifact from the workflow run (unverified).
6. To publish, follow §5.

## 3. Connector limits (user reports, unverified)
- Writes under `.github/workflows/` may fail; the owner pastes workflow files in GitHub's web editor.
- Binary files are not pushed; use vector XML icons.
- CI logs may be unreadable from chat; share the error text.

## 4. Planned workflows (behaviour unverified)
| Workflow | Trigger | Steps | Permissions |
|---|---|---|---|
| CI | pull request; push to `main` | checkout, JDK 17, pinned Gradle with checksum, lint, unit tests, debug build, upload APK artifact | `contents: read` |
| Release | tag `v*` | tests, signed release build, SHA-256, attach to GitHub Release | `contents: write` |

A tag containing `-` (for example `v0.1.0-rc.1`) is a pre-release. Debug builds use a separate application ID suffix.

## 5. Publishing from the phone [R41, not read]
Creating a tag starts publication, so checks come first.

**Pre-release**
1. Note the commit on `main` and confirm CI passed.
2. Install its debug APK and run the pre-release gates (Testing strategy §6).
3. Record the results in a GitHub issue.
4. Only if the gates pass: draft a release, create a `-rc` tag on that commit, mark it pre-release, publish.

**Stable release**
1. Install the signed pre-release APK and run the stable gates.
2. Record the results.
3. Only if the gates pass: create the stable tag **on the same commit** and publish.
4. The workflow builds again from that commit: check its run, version and signature, then install it once to confirm it starts. If it does not, withdraw the release.

## 6. Signing without a computer
1. In Termux, install a JDK and create a keystore with `keytool`.
2. Back it up offline in two places. Without the key, updates cannot be installed over the existing app.
3. Add the Base64 keystore and passwords as GitHub Actions secrets. Base64 is not encryption [R40].
4. Never paste them in chat, commits, issues or artifacts.

Do not generate the key in a public workflow run. Signing secrets are used only by the tag workflow. Commands will be verified before use.

## 7. Versioning
Semantic versions; `versionCode` always increases; release notes list tested items and limits. No in-app updater.

## 8. Installing
Download from Releases, allow installs from the browser, install, then allow restricted settings if asked [R22]. After the 2027 global rollout an unregistered app needs ADB or the advanced flow [R21].

## 9. Commit privacy
The repository is public. Keep GitHub's private-email setting on and check new commits.

## 10. Gate
No source code, build scripts or workflows until the specification and capability matrix are approved.
