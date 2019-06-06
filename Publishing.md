This is for maintainers of IOV-Core only.

## How to publish docs

1. Make sure iov-core and iov-core-docs are checked out in the same parent folder.
2. Checkout branch `gh-pages` in iov-core-docs. Caution: force pushing is done on that branch
3. In iov-core do `yarn install && yarn build && yarn docs && ./copy_docs.sh`
4. In iov-core-docs do `git reset master && git add ./latest && git commit -m "Update docs"`
5. Review what you just did and force push `gh-pages` to `origin`

## How to publish to npm

1. Login using `npm login`
2. Run `git clean -xdf && yarn install && yarn build`
3. Run `./scripts/add_nonce.sh && git add packages/ && git commit -m "Add nonce"`
4. Run `./node_modules/.bin/lerna publish`
5. Or for pre-releases run `./node_modules/.bin/lerna publish --dist-tag next` and select a pre-release version