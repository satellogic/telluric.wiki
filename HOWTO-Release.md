1. Update version in docs: https://github.com/satellogic/telluric/blob/master/docs/source/conf.py
2. `git commit -m 'Bump version'` directly on `master` branch
3. `git tag -a vX.Y.Z`, and `Version X.Y.Z` in the tag message (versioneer takes care of the rest)
4. Check that there are no leftover files (`git clean -i` or clean clone)
5. Generate sdist and bdist_wheel: `python setup.py sdist bdist_wheel`
6. Upload to test environment to see that everything works: `twine upload dist/* --repository-url https://test.pypi.org/legacy/` (note: if there are old releases in `dist/*`, twine will complain)
7. If everything is correct, upload to production environment: `twine upload dist/* --repository-url  https://upload.pypi.org/legacy/`
8. `git push upstream master && git push upstream --tags`
9. Advance version in `docs

