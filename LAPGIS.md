# Next Geography's branch of django-auth-adfs

`lapgis-1.10.1` is upstream `snok/django-auth-adfs` 1.10.1 (the last release for Django 3.0 and
Python 3.8) with one change: its PyJWT requirement also admits 1.7.1, which LAPGIS's
djangorestframework-jwt 1.11 needs beside it. The package's own code is upstream's, unchanged; its
test suite passes on Django 3.0.5, PyJWT 1.7.1, cryptography 3.4.8.

LAPGIS installs it by commit (server/requirements.txt). Everything LAPGIS needs beyond upstream
(the token-check modes, account lookup, failure page, log scrubbing) lives in the LAPGIS repository,
in subclasses and settings, never here. When LAPGIS moves to PyJWT 2 (the Django 4.2 / Python 3.12
step) this branch goes: install upstream's release from PyPI instead.

The older `v1.9.4` branch (upstream 1.10.0 with verification switched off and claims printed) is what
LAPGIS 2.5.263 and earlier install; do not build on it.
