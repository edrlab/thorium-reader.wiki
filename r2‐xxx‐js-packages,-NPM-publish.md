## components (ordered)

* r2-utils-js
* r2-lcp-js
* r2-shared-js
* r2-opds-js
* r2-streamer-js
* r2-navigator-js

## release steps

* `cd r2-xxx-js` ( https://github.com/readium/r2-xxx-js/ )
* `npm run build:all`
* `npm run test`
* `git commit -a -m "v__VERSION__" && git push`
* `npm run gitrev`
* `npm run gitdist`
* `npm publish`
* `git tag --list`
* `GIT_COMMITTER_DATE="$(git show develop --format=%aD | head -1)" git tag -a "v1.14.2" develop -m "tag v1.14.2" && git push --tags origin develop && git tag --list --format='%(refname)   %(taggerdate)'`
* `cd ../r2-xxx-js-dist` ( https://github.com/edrlab/r2-xxx-js-dist/ )
* `git tag --list`
* `GIT_COMMITTER_DATE="$(git show develop --format=%aD | head -1)" git tag -a "v1.14.2" develop -m "tag v1.14.2" && git push --tags origin develop && git tag --list --format='%(refname)   %(taggerdate)'`
