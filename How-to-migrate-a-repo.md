# Prepare the original repo

```console
git clone <original-repo>
pushd <original-repo>
# Create a folder named <original-repo> and put everything tracked into it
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
# Now merge
git merge --allow-unrelated-histories <original-repo>/main
# Reorganize the layout
popd
```

# Create a PR

TODO

# Merge the PR

TODO

# After merging

TODO