Instructions assume a correctly configured development environment.

# Preparation

1. Update the version in the `VERSION` file.
1. Update `CHANGELOG.md` (review the commit history).
1. Push all commits on `master` and check all builds pass.

# Releasing

1. Build the source distribution: `python setup.py sdist`
1. Build the universal wheel: `python setup.py bdist_wheel`
1. Sanity check the distribution: `twine check dist/*`
1. Upload the new release: `twine upload dist/*`

# Post-release

1. Add a new Git tag corresponding to the release.
1. Fast-forward the `stable` branch to match `master`.
1. Update any internal repositories to use the new version.