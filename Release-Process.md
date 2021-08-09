## What is a release?

A release is created whenever we have stable code that includes new features, enhancements or bug fixes that we want to go to production. Generally releases are done by an individual on the release team.

## How do we create a release?

We create a release and deploy it to production through the following steps:

### 1) Update documentation

- Create version entry in CHANGELOG.md, and add unreleased changes to it
- Update version number in package.json and package-lock.json

### 2) Create version commit

Here there are two options:

a) Create a new branch, create commit with the commit message being the version number for the release i.e. "v1.2.4" and submit in a PR for review (ensure nothing is merged while this PR is up and if so, update to include those changes)

b) If you are a repo admin, commit directly to main with the same commit message and push to remote.

### 3) Create release on Github

1. Go to "Releases" on Github and draft a new release
2. The "Tag version" box is where we put the release version number in the format "v1.2.4".
3. Ensure the tag is pointing at the commit you want to create the build for.
4. "Release title" should be the version number in the previously mentioned format.
5. Release description can be the changes copy-pasted from the changelog.
6. Submitting with "Publish release" will trigger the production pipeline

### 4) Build and deploy new release to production

1. In the production pipeline, a build of the application will be created at the commit that has been tagged with a version number
2. Monitor pipeline in AzureDevOps to ensure succesful build
3. When build is complete, go the Azure Portal and enter the production subscription SCLabs resource group.
4. Select the Service Canada Labs app service resource and swap the container from staging slot into production slot.
5. New build should now be running at the production URL

More documentation here: https://014gc.sharepoint.com/:w:/r/sites/DECD/_layouts/15/Doc.aspx?sourcedoc=%7B3f4b93ba-26ed-4a98-b44f-04d05c771ec6%7D&action=edit&wdPid=6a83be5f&cid=b3353d2d-fc7d-4669-b3b7-bb6eea6a5485