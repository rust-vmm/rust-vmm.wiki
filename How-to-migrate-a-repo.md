# Prepare the original repo

```console
git clone <original-repo>
pushd <original-repo>
# Create a folder named <original-repo> and put everything tracked into it
# This is to avoid conflicts while merging into rust-vmm monorepo
mkdir <original-repo>
mv <everything-tracked-in-repo> <original-repo>
# Commit this change locally
git add ... & git commit -s ...
# Now the original repo to be merged is ready
popd
```

# Do the merge

```console
git clone https://github.com/rust-vmm/rust-vmm
pushd rust-vmm
# Create a branch before merge
git checkout -b merge-<original-repo>-into-rust-vmm
# Add prepared repo as local remote to fetch
git remote add <original-repo> ../<original-repo>
git fetch <original-repo>
# Now merge preserving the original SHA1 commits
git merge --allow-unrelated-histories <original-repo>/main
# Reorganize the layout (see the steps below)
popd
```

While reorganize the repo layout, make sure you have checked the following:

- [ ] Add `<original-repo>` (or members of `<original-repo>` if it is already a workspace) as a member of rust-vmm monorepo workspace in `Cargo.toml` (No nested workspaces)
- [ ] In `<original-repo>/Cargo.toml`, change the `repository` field to `repository.workspace = true`
- [ ] In `<original-repo>/Cargo.toml`, change all rust-vmm dependencies to use the local path in addition to the crates.io version. This is needed so that we test all changes together.
- [ ] Move and modify (when necessary) auto-publishing github action (like `.github/workflows/release-*.yml`). If not publish action exist, create one based on the existing ones in the repository.
- [ ] Merge `<original-repo>/.cargo/config.toml` into `.cargo/config.toml` since the cargo book [states](https://doc.rust-lang.org/cargo/reference/config.html#hierarchical-structure) that if cargo is invoked from a workspace then config.toml within packages are not read.
- [ ] Merge `<original-repo>/CODEOWNERS` into `CODEOWNDERS`, list them after `<original-repo>` entry
- [ ] Merge `<original-repo>/.gitignore` into `.gitignore`
- [ ] If there is a custom pipeline, update it such that tests only get called when the code in the targeted crate is changed. See the [vm-memory custom pipeline](https://github.com/rust-vmm/rust-vmm/blob/main/vm-memory/.buildkite/custom-tests.json) for an example of how to achieve this.
- [ ] IMPORTANT: Custom pipeline are NOT automatically called by the CI. One of the Buildkite pipeline maintainers have to manually call it. This step is required before merging the PR. Ask one of the [maintainers](https://github.com/rust-vmm/community/blob/main/INFRASTRUCTURE.md#buildkite-ci) to update the pipeline for you.

# Create a PR

```console
# Push the new branch in your rust-vmm fork
git push merge-<original-repo>-into-rust-vmm <your-remote-fork>
```

Create a PR on https://github.com/rust-vmm/rust-vmm/compare and in the description add the following TODO list keeping it updated:
```
- [ ] Open PR with the merge of the `<original-repo>` into rust-vmm
  - [ ] Add `<original-repo>` (or members of `<original-repo>` if it is already a workspace) as a member of rust-vmm monorepo workspace in `Cargo.toml` (No nested workspaces)
  - [ ] In `<original-repo>/Cargo.toml`, change the `repository` field to `repository.workspace = true`
  - [ ] In `<original-repo>/Cargo.toml`, change all rust-vmm dependencies to use the local path in addition to the crates.io version. This is needed so that we test all changes together.
  - [ ] Move and modify (when necessary) auto-publishing github action (like `.github/workflows/release-*.yml`). If not publish action exist, create one based on the existing ones in the repository.
  - [ ] Merge `<original-repo>/.cargo/config.toml` into `.cargo/config.toml` since the cargo book [states](https://doc.rust-lang.org/cargo/reference/config.html#hierarchical-structure) that if cargo is invoked from a workspace then config.toml within packages are not read.
  - [ ] Merge `<original-repo>/CODEOWNERS` into `CODEOWNDERS`, list them after `<original-repo>` entry
  - [ ] Merge `<original-repo>/.gitignore` into `.gitignore`
  - [ ] If there is a custom pipeline, update it such that tests only get called when the code in the targeted crate is changed. See the [vm-memory custom pipeline](https://github.com/rust-vmm/rust-vmm/blob/main/vm-memory/.buildkite/custom-tests.json) for an example of how to achieve this.
  - [ ] IMPORTANT: Custom pipeline are NOT automatically called by the CI. One of the Buildkite pipeline maintainers have to manually call it. This step is required before merging the PR. Ask one of the [maintainers](https://github.com/rust-vmm/community/blob/main/INFRASTRUCTURE.md#buildkite-ci) to update the pipeline for you.
- [ ] Post Merge Actions (gatekeepers)
  - [ ] Move all issues still open from <original-repo> to the [rust-vmm](https://github.com/rust-vmm/rust-vmm) repo
    - [ ] Open each single issue
    - [ ] Click on **`-> Transfer issue`** button
    - [ ] Select `rust-vmm` repo
  - [ ] Ask to move open PRs
    - [ ] Close the PR (there is no way to move them)
    - [ ] Leave a message for the author asking to re-open it in the new [rust-vmm](https://github.com/rust-vmm/rust-vmm) repo (e.g. _@ `<pr-author>` are you still interested in getting this PR merged? If yes, could you please re-open it in https://github.com/rust-vmm/rust-vmm/. We moved `<original-repo>` there._)
  - [ ] Move security advisors (it seems there is no way to move them, so we need to close and re-create)
    - [ ] Add a reference to the original one
    - [ ] Copy all the discussions to the new one
  - [ ] Archive the repository [NOTE: only maintainers have permissions to do these actions)
     - [ ] Update the About section of the repository to specify that it's now an archive and the code was moved: "This is a public archive. The code now lives in the mono-repo: https://github.com/rust-vmm/rust-vmm/"
     - [ ] Archive the repository
- Update CODEOWNERS
  - [ ] Open an issue in the [rust-vmm](https://github.com/rust-vmm/rust-vmm) using the template in https://github.com/rust-vmm/rust-vmm/wiki/How-to-migrate-a-repo#codeowners
  - [ ] Grant write access to active code owners once they answer the issue via `Settings -> Collaborators and teams -> Add people -> @username -> Write role`
  - [ ] Update CODEOWNERS file removing inactive code owners after _Removal date_

```

# Merge the PR

After the PR is approved, maintainers must merge it with **`Create a merge commit`** button to preserve the history.

Note: merge commits are currently disabled, so before merging the migration PR, the maintainer should enable it via `Settings -> General -> Pull Requests -> Allow merge commits` and disable it after merging.

# After merging

- [ ] Move all issues still open from <original-repo> to the [rust-vmm](https://github.com/rust-vmm/rust-vmm) repo
  - [ ] Open each single issue
  - [ ] Click on **`-> Transfer issue`** button
  - [ ] Select `rust-vmm` repo
- [ ] Ask to move open PRs
  - [ ] Close the PR (there is no way to move them)
  - [ ] Leave a message for the author asking to re-open it in the new [rust-vmm](https://github.com/rust-vmm/rust-vmm) repo (e.g. _@ `<pr-author>` are you still interested in getting this PR merged? If yes, could you please re-open it in https://github.com/rust-vmm/rust-vmm/. We moved `<original-repo>` there._)
- [ ] Move security advisors (it seems there is no way to move them, so we need to close and re-create)
  - [ ] Add a reference to the original one
  - [ ] Copy all the discussions to the new one
- [ ] Archive the repository [NOTE: only maintainers have permissions to do these actions)
   - [ ] Update the About section of the repository to specify that it's now an archive and the code was moved: "This is a public archive. The code now lives in the mono-repo: https://github.com/rust-vmm/rust-vmm/"
   - [ ] Archive the repository

# CODEOWNERS

Repo migration is an excellent opportunity to implement the [code owners policy](https://github.com/rust-vmm/community/blob/main/MAINTAINERS.md#inactive-codeowners-policy) that we defined but never implemented. So before granting write access to all new code owners, we can do the following steps:

- [ ] Open an issue in the [rust-vmm](https://github.com/rust-vmm/rust-vmm) repo using the following template (replace `TODO_*`) like we did in https://github.com/rust-vmm/rust-vmm/issues/22
```
After moving `TODO_ADD_CRATE_NAMES` crate to the mono-repo, we’re trying to get a better understanding of the CODEOWNERS situation. We’ve established a policy, but we’ve never enforced it, so before granting access to this new repository, we’d like to explicitly ask all code owners if they’re still interested in maintaining this crate.

Currently, listed are: TODO_ADD_CODEOWNERS_USERNAMES

According to our [Inactive CODEOWNERS Policy](https://github.com/rust-vmm/community/blob/main/MAINTAINERS.md#inactive-codeowners-policy):

1. We will wait **1 month** from the date of this issue before proceeding with
   any removals
2. If you are still interested in maintaining your repository, please comment on
   this issue
3. If you are no longer able to maintain the repository, no action is needed -
   we will proceed with the removal after the notification period
4. You can be re-added as a CODEOWNER at any time in the future by pinging
   current maintainers or opening a PR

Being removed from CODEOWNERS doesn't mean you aren't wanted as a maintainer.
It's simply to help us track active maintainers and adjust approval rules
accordingly.

If you have any questions or concerns, please comment below.

**Removal Date:** TODO_ADD_DATE_1_MONTH_AFTER_TODAY
```
- [ ] Grant write access to active code owners once they answer the issue via `Settings -> Collaborators and teams -> Add people -> @username -> Write role`
- [ ] Update CODEOWNERS file removing inactive code owners after _Removal date_