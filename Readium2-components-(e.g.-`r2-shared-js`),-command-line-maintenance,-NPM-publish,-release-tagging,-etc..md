Thorium depends on:

* `r2-utils-js` (`1.0.25`)
* `r2-lcp-js` (`1.0.30`)
* `r2-shared-js` (`1.0.51`)
* `r2-opds-js` (`1.0.35`)
* `r2-streamer-js` (`1.0.34`)
* `r2-navigator-js` (`1.7.1`)

(versions as of 14 May 2021)

GitHub URL example: https://github.com/readium/r2-shared-js

NPM URL example: https://www.npmjs.com/package/r2-shared-js

Note that each package has a "dist" counterpart that mirrors the NPM published package in a GitHub EDRLab repository:

* `r2-utils-js-dist`
* `r2-lcp-js-dist`
* `r2-shared-js-dist`
* `r2-opds-js-dist`
* `r2-streamer-js-dist`
* `r2-navigator-js-dist`

GitHub URL example: https://github.com/edrlab/r2-shared-js-dist

The order of the packages in the list above matters, in the sense that `navigator` depends on `streamer` which depends on `opds` which depends on `shared` which depends on `lcp` which depends on `utils` (and of course there are additional dependency branches such as `streamer` depends on `utils` etc., always in the same direction). Naturally, there are no circular dependencies.

Packages can be updated individually and semantic versioning should be adhered to, in such a way that that aforementioned dependency cascade is never broken. At the tip of this chain of dependencies there is Thorium itself, but also `r2-testapp-js`.

Let's assume that the `develop` branch of package `r2-xxx-js` has evolved since the last official NPM publish, and it is now time to cut a new release. Here is a typical workflow:

* `cd r2-xxx-js`
* edit `package.json` and `package-lock.json` to bump the version field.
* edit `CHANGELOG.md` by duplicating the latest release section (make sure to update all links that contain version tags)
* make sure to use the latest dependencies (tip: `npm update r2-utils-js r2-lcp-js r2-shared-js r2-opds-js r2-streamer-js r2-navigator-js && git --no-pager diff`)
* make sure everything builds correctly (`npm run build:all`)
* save work locally and on the server (`develop` branch): `git commit -a -m "va.b.c" && git push` (change `va.b.c` to the actual version)
* NPM upload: `npm run gitrev && npm run gitdist && npm publish && git --no-pager tag --list`
* create a release tag:
```
GIT_COMMITTER_DATE="$(git show develop --format=%aD | head -1)" \
git tag -a "va.b.c" develop -m "tag va.b.c" \
&& git push --tags origin develop \
&& git --no-pager tag --list --format='%(refname)   %(taggerdate)'
```
* move into the "dist" folder: `cd ../r2-xxx-js-dist && git tag --list`, and redo the release tag command (above bullet point)

The above procedure can be repeated for the entire ordered sequence of packages, typically when updating NPM dependencies and refreshing the `package-lock.json` of each project. The recommended utility is `ncu` "NPM Check Updates" ( https://www.npmjs.com/package/npm-check-updates ), which indicates via the command line which dependencies are out of date (watch out for those major semantic versioning increments which can break the build!). Typical workflow:

* `ncu` (to have an overview of minor / major updates)
* `npm update` (to perform the minor updates). This should update both `package.json` and `package-lock.json`
* `rm -rf node_modules && rm package-lock.json && npm install` (to create a clean NPM lockfile)
* `npm run build:all` (+ tests, if any, to make sure everything still works with the updated package dependencies)
