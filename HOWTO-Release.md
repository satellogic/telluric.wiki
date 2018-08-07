1. git tag
2. Check that there are no leftover files (git clean -i or clean clone)
3. Generate sdist and bdist_wheel: python setup.py sdist bdist_wheel
4. Upload to test environment to see that everything works: twine upload dist/* --repository-url https://test.pypi.org/legacy/
5. If everything is correct, upload to production environment: twine upload dist/* --repository-url https://pypi.org/legacy/

