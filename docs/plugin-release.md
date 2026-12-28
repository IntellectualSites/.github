# Releasing a plugin

There is no fixed release cycle. We release when there are changes worth shipping, and security fixes as soon as they are ready.

## 1. Release commit

1. Replace the `TODO` placeholders in `@since` and `@Deprecated` with the version you are releasing.
2. Remove `-SNAPSHOT` from the version in `build.gradle.kts`. For FastAsyncWorldEdit, change the `version` format from `"%s-%s", rootVersion, snapshot` to `"%s", rootVersion`.
3. Commit as `Release 1.2.3`, push to `main` and wait for the build to pass.

The build publishes the artifacts to Maven Central and updates the javadocs. For FastAsyncWorldEdit, it publishes to Modrinth too.

## 2. GitHub release

Review the drafted release, make sure that the tag matches the version, and publish it.

Do this **before** pushing the next snapshot version. The tag is created from the latest commit on `main`, and has to point to the release commit.

## 3. Remaining uploads and announcements

| Project | Automated when publishing the GitHub release | Manual |
|---|---|---|
| FastAsyncWorldEdit | GitHub release asset | CurseForge upload, Discord announcement |
| FastAsyncVoxelSniper | GitHub release asset, Modrinth, CurseForge, Discord announcement | - |
| PlotSquared | Discord announcement | SpigotMC upload |

Build the PlotSquared artifact for SpigotMC from the release commit, and add the `-Premium` suffix to it.

If you don't have access to a platform, let a maintainer know before you start the release.

## 4. Back to snapshot

Increase the version to the next patch version, add `-SNAPSHOT` again (for FastAsyncWorldEdit, restore the `version` format), and commit as `Back to snapshot for development`.

## 5. Documentation

Update the versions in the [documentation](https://github.com/IntellectualSites/documentation) repository:

- FastAsyncWorldEdit: `fastasyncworldedit/API/api-usage.md`
- PlotSquared: `plotsquared/api/api-documentation.md`
