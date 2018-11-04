## How to publish to npm

1. Login using `npm login`
2. Run `git clean -xdf && yarn install && yarn build`
3. Run `npm publish`
4. Run `git push && git push --tags`