# Development Workflow (phone only)

**Status:** design. No workflow files exist yet.

## 1. Branches
- `main`: reviewed and buildable.
- `feature/*`, `fix/*`, `docs/*`: one topic each.
- Claude commits to a branch; the owner reviews and merges.
- Recommended after approval: protect `main` and release tags.

## 2. Routine
1. Give an instruction in chat.
2. Claude creates a branch and commits.
3. Open the pull request in Chrome: `https://github.com/saradaotchiha999-hash/ilot-dynamique-android/compare/main...BRANCH?expand=1`
4. Read the checks, then merge.
5. Install a test APK from Releases.

## 3. Connector limits
- Writing under `.github/workflows/` is reported to fail. The owner pastes workflow files with GitHub's web editor.
- Binary files (Gradle wrapper JAR, keystore, images) are not pushed; use vector XML icons.
- CI status may be unreadable from chat; share the error log text.

## 4. Planned workflows
| Workflow | Trigger | Steps | Permissions |
|---|---|---|---|
| CI | pull request, push to `main` | checkout, JDK 17, pinned Gradle, lint, unit tests, debug build | `contents: read` |
| Release | tag `v*` | tests, signed release build, checksum, GitHub Release | `contents: write` |

Debug builds use a separate application ID suffix, since CI debug keys change between runs. Test builds meant to update each other are signed with the release key and published as pre-releases.

## 5. Signing without a computer
1. In Termux, install a JDK and create a keystore with `keytool`.
2. Back it up offline in two places. Losing it means users must uninstall to update.
3. Add the Base64 keystore and passwords as GitHub Actions secrets (repository Settings, Secrets and variables).
4. Never paste them in chat, commits, issues or artifacts.

Detailed commands will be provided and verified at that stage. Do not generate the key in a public workflow run.

Signing secrets are used only by the tag workflow, never by pull request builds. Pin third-party actions by commit SHA.

## 6. Versioning
Semantic versions (`v0.1.0`); `versionCode` always increases; release notes list tested items and known limits.

## 7. Installing on the phone
Download the APK from Releases, allow installs from the browser, install, then allow restricted settings in the app's system info page before enabling accessibility and notification access. Developer verification may add steps from 2027.

## 8. Privacy of commits
The repository is public. Enable GitHub's private email setting and check the author address of new commits.

## 9. Gate
No source code, build scripts or workflows until the specification and capability matrix are approved.
