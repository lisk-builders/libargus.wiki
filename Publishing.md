## How to publish to npm

1. Login using `npm login`
2. Set version: `npm version [<newversion> | major | minor | patch]`
3. Run `git clean -xdf && yarn install && yarn build`
4. Run `npm publish && git push && git push --tags`