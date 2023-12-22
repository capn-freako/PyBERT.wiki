# _PyBERT_ Release Notes

**Note:** For versions more recent than 4.1.1, please see the [_Releases_ page](https://github.com/capn-freako/PyBERT/releases).

Release notes are given _incrementally_, relative to the previous release.

## 4.1.1

Implemented _single source_ versioning of both _PyBERT_/_PyIBIS-AMI_ and dependencies.

**Note:** This is another "for developers only" build infrastructure maintenance release.
There are no functional improvements from a user perspective.
Non-developing users need not update.

- Moved from `numpy x.x` to `numpy {{ numpy }}`, as per new best practice.

- Reintroduced `qt >=5` host/run requirement, to correct previous erroneous deletion.

- Cleaned up some redundant dependencies in `meta.yaml` files.

## 4.1.0

Brought the _Conda_ build infrastructure up-to-date w/ current best practices.

**Note:** This is really just a maintenance release containing no new or modified functionality.
It would have normally been numbered: 4.0.7.
However, we changed the [installation instructions](https://github.com/capn-freako/PyBERT/wiki/instant_gratification#installation-and-setup) significantly and, therefore, felt that a bump in the minor version number was in order.

- Engaged the new _Jinja_ templating `{{compiler()}}` and `{{cdt()}}` mechanisms in `meta.yaml` files, for two reasons:

    - Eliminates the ugly commented/uncommented `vs2019_win-64` directive, to support _Windows_.
(Although, now we know that we could've used a "selector", to make that less ugly.)

    - Lays the groundwork for implementing cross-compiling, facilitating single platform building of all 4 distributions: `win-64`, `linux-64`, `osx-64`, and `osx-arm64`.

- Bumped the `pillow` version requirement to: `>=9.4`, in the _Enable_ `meta.yaml` file, due to a bug in v9.3.

- Changed _PyBERT_ from a `noarch` to a platform specific build.

- Introduced a `conda_build_config.yaml` file and changed `meta.yaml` files from `numpy x.x` to `numpy {{numpy}}` syntax, accordingly.

- Backed off from _PySide6_ back to _PySide2_, as _PySide6_ isn't available from `conda` yet.

- Moved the `ETSConfig.toolkit` selectors into `__init__.py`, where they'll be easier to find for people, who want to try different GUI back-ends.

## 4.0.6

Brought the _Pip_ packaging/distribution infrastructure up-to-date w/ current best practices.
