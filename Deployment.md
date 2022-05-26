* Install deployment utilities:
  ```
  pip install bumpversion twine
  ```

* Update version:
  ```
  bumpversion --current-version <curr-version> <major/minor/patch> <files>
  ```
  * Specify `major`, `minor`, or `patch` based on the kind of update to the package.
  * `<files>` includes all the files where version is specified and would need to be updated. Currently, only `setup.py` contains the version.

* Build the package:
  ```
   python3 setup.py sdist
   ```
   This will generate source distribution `.tar.gz` in the `dist/` dir.

* Validate:
  Check the contents of the package and ensure it contains relevant files from the package
  ```
  tar tzf dist/fuse_cdm-{version}.tar.gz
  ```

* Publish on PyPI:
  ```
  twine upload dist/*
  ```
  * Specify login details for PyPI. The username is `renci-txscience`.
  * This will publish the package [here](https://pypi.org/project/fuse-cdm/).

