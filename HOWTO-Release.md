1. Update version in docs: https://github.com/satellogic/telluric/blob/master/docs/source/conf.py
2. `git tag` (versioneer takes care of the rest)
3. Check that there are no leftover files (`git clean -i` or clean clone)
4. Generate sdist and bdist_wheel: `python setup.py sdist bdist_wheel`
5. Upload to test environment to see that everything works: `twine upload dist/* --repository-url https://test.pypi.org/legacy/` (note: if there are old releases in `dist/*`, twine will complain)
6. If everything is correct, upload to production environment: `twine upload dist/* --repository-url  https://upload.pypi.org/legacy/`

