
1
---
1. Make sure you're on the `master` branch and have no changes.
1. `git checkout -b {version}-prerelease`
1. Run `yarn run update-version-to {version}`
1. Update `README.md` of `vscode-extension-pack-kogito-kie-editors` with the release notes.
1. Update `pom.xml` of `kie-bc-editors-unpacked` with the version to be used for BPMN, DMN and TestScenario editors.
1. `yarn run init && yarn run build:prod`
1. `git add .`
1. `git commit -am "Release {version}"`

2
---
1. `git push origin {version}-prerelease` ⟶ **⚠ This will trigger a GitHub Workflow**
     - Create draft release - `prerelease.yml`

> > This workflow will create a Draft Release on GitHub with the artifacts ready. It will also update the `kogito-online` GitHub page to contain the resources for the next version of the Chrome Extension. If something's wrong, you can push again and the `kogito-online` GitHub page will be updated again and a **new** Draft Release will be created on GitHub.
1. Wait for GitHub Workflow "Create draft release" to be complete.
1. Perform sanity checks with the artifacts 
    - use this as guidance: https://docs.google.com/spreadsheets/d/18Qj9EzIJQhseZzH2Q2GhNibr_0vuKSqrvdBdf0KX7p4/edit#gid=0
1. Change the `target` branch for the release to `{version}-prerelease`
1. Write the release text
1. Publish release  ⟶ **⚠ This will trigger _two_ GitHub Workflows**
    - Publish release artifacts - `publish_artifacts.yml`
    - Publish Chrome Extension to the Chrome Web Store - `publish_chrome_ext.yml`

> >  The first Workflow will finish updating `kogito-online` GitHub Page. That means updating the `/editors/latest` URI to point to the version that was just released. It will also **publish the artifacts to NPM, so it cannot be re-run**. 

> >  The second Workflow will publish the Chrome Extension to the Chrome Store. It'll probably not be available instantly, but you can check it on the [Google Dev Console](https://console.developers.google.com)

3
----
1. Wait for "Publish release artifacts" to be ready
1. `git push origin master`
1. Run `yarn run update-version-to {next-version}`
1. `git commit -am "Bump version to {next-version}"`
1. `git push origin master`

> >  **Done!** ✅

> >  After all that, you should have two commits on `master`:

> > 	1. Release {version}
> > 	2. Bump version to {next-version}

> >  You should also have a tag called `{version}` with non-empty `packages/kie-bc-editors-unpacked/[bpmn/dmn]` folders and a `yarn.lock` on the repository root dir.
