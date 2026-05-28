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
- [ ] Move and modify (when necessary) auto-publishing github action (like `.github/workflows/release-*.yml`)
- [ ] Merge `<original-repo>/CODEOWNERS` into `CODEOWNDERS`, list them after `<original-repo>` entry
- [ ] Merge `<original-repo>/.gitignore` into `.gitignore`

# Create a PR

```console
# Push the new branch in your rust-vmm fork
git push merge-<original-repo>-into-rust-vmm <your-remote-fork>
```

- [ ] Create a PR on https://github.com/rust-vmm/rust-vmm/compare

# Merge the PR

After the PR is approved, maintainers must merge it with **`Create a merge commit`** button to preserve the history.
Note: merge commits are currently disabled, so before merging the migration PR, the maintainer should enable it via "_Settings -> General -> Pull Requests -> Allow merge commits"_ and disable it after merging.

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