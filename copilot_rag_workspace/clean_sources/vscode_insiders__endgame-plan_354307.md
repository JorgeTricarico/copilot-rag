# VS Code Insiders Roadmap: 1.151.1 Endgame
- **Issue Number**: #354307
- **Category**: `endgame-plan`
- **State**: open
- **Source Issue**: https://github.com/microsoft/vscode/issues/354307

Security recovery: 1.151.1 ships a patched Electron. There are no candidate issues, and the fix is desktop only.

- [x] Create a milestone `1.151.1` **@bhavyaus**
- [x] Bump the version to `1.151.1` (#354306). `pnpm-lock.yaml` doesn't record the version, so no lockfile changes are expected. **@bhavyaus**
- [x] Build and release `insiders` from `main`
- [x] Check https://github.com/microsoft/vscode/compare/release/1.151 to ensure no other commits have been made in the release branch **@bhavyaus**
- [x] Build `stable` for all platforms from `release/1.151` **@bhavyaus**
- [ ] Release `stable` to Microsoft internal and smoke test it (About shows `1.151.1`) **@bhavyaus**
- [ ] Update the release notes @ntrogh
- [ ] Publish website @ntrogh
- [ ] Publish stable build: supersede the 1.151.0 rollout with 1.151.1 **@bhavyaus**
- [ ] Create an official release **@bhavyaus**
  - [ ] Create a tag (make sure you pull the release branch first): `git tag 1.151.1 release/1.151`
  - [ ] Push the tag: `git push origin 1.151.1`
  - [ ] Create a GitHub release: [Open the GitHub tags](https://github.com/microsoft/vscode/tags), and click far right `... > Create Release`. Use the correct title and description from our release notes. [Example](https://github.com/microsoft/vscode/releases/tag/1.81.1)
- [ ] Close the milestone on [GitHub](https://github.com/microsoft/vscode/milestones) **@bhavyaus**
