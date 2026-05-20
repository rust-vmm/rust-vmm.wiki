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

TODO

# Merge the PR

TODO

# After merging

TODO