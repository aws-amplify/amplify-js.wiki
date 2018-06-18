An `unstable` release is published with every merged PR and from the `master` branch. This generally occurs at ~5 times per week. You can install the unstable/beta/alpha versions with:

```js
$ npm install aws-amplify@x.x.x-unstable.xx
$ npm install aws-amplify-react@x.x.x-unstable.xx
$ npm install aws-amplify-react-native@x.x.x-unstable.xx
$ npm install aws-amplify-angular@x.x.x-unstable.xx

```

The CHANGELOG for each package is kept up-to-date automatically with [Conventional Commimts](https://conventionalcommits.org/). Please ensure PRs/Features are named appropriately. A two week rolling stable release will then be merged to a stable (release) branch for the corresponding major.minor version.