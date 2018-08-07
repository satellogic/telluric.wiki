1. `git tag` (versioneer takes care of the rest)
2. Check that there are no leftover files (`git clean -i` or clean clone)
3. Generate sdist and bdist_wheel: `python setup.py sdist bdist_wheel`
4. Upload to test environment to see that everything works: `twine upload dist/* --repository-url https://test.pypi.org/legacy/` (note: if there are old releases in `dist/*`, twine will complain)
5. If everything is correct, upload to production environment: `twine upload dist/* --repository-url  https://upload.pypi.org/legacy/`

