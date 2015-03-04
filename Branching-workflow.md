> Work in progress.

* `master` is the integration branch (i.e. next/develop/whatever)
* features in `feature/name`
* releases in `release/major.minor` updated with hotfixes
* tagged releases
* `stable` is the latest stable version (NOTE: copy `release/2.2` to `stable` since it's the current stable)

Alpha/Beta releases:

* `release` branch is created for the first alpha or beta release (`release/x.x`)
* tag every release
* stable commit pointer is moved to latest commit from release branch when releasing stable
* release branches can be safely deleted when creating a new minor or major release

Other tips:

* it might be not useful to use `--no-ff` sometimes, e.g. when moving the stable pointer forward.