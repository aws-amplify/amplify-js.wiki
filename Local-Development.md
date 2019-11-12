Developing local requires yarn with yarn workspaces. In general, when contributing, fork the master branch and clone your fork, then from the root directory run:

```
$ git clone git@github.com:aws-amplify/amplify-js.git
$ cd amplify-js
$ yarn config set workspaces-experimental true (only required if using yarn version < 1.0)
$ yarn
$ yarn bootstrap
$ yarn build
```

NOTE: If you are working on packages/aws-amplify-react or other that depend on aws-amplify core and are making changes to both. You will need to update the package dependency of `packages/aws-amplify-react/package.json` to point to `aws-amplify: 'file:../aws-amplify'` then run `yarn build --scope aws-amplify-react`.

This will install all dependencies for all `/packages`. The build command is there because the amazon-cognito-identity-js library requires a build prior to running since other packages depend on it. Yarn workspaces will wire everything up for local dependencies i.e. packages/aws-amplify-react will automatically use packages/aws-amplify without you needing to modify the package.json. Once this is complete you can either `yarn link` from packages/aws-amplify then `yarn add aws-amplify` from your project, or install it locally:

```
$ create-react-app my-amplify-app
$ cd my-amplify-app
$ yarn add ../aws-amplify/packages/aws-amplify
$ yarn add ../aws-amplify/packages/aws-amplify-react
```

The same process applies for React Native

```
$ create-react-native-app myAmplifyApp
$ cd myAmplifyApp
$ yarn add ../aws-amplify/packages/aws-amplify-react-native
``` 
If you are not using CRNA or Expo, you need to link the native module for BigInteger calculations on native devices:

```
$ cd myAmplifyApp
$ react-native link amazon-cognito-identity-js
```

To run tests:

```
$ yarn run test --scope @aws-amplify/auth
$ yarn run test --scope aws-amplify-react
```

There is a commit hook that will run the tests prior to committing. Please make sure if you are going to provide a pull request to be sure you include unit tests with your functionality and that all tests are passing.

## Other tips

After cloning & running `yarn bootstrap` / `yarn build` of the whole package, the best way to develop locally is to link the individual package you’re working on and run lerna in watch mode.

For example if you clone Amplify and you want to make some changes for a PR, you’ll have a sample project and then link it:

```sh
# Run watch mode while editing (auth for example):
$ npx lerna exec --scope @aws-amplify/auth yarn link
$ npx lerna exec --scope @aws-amplify/auth yarn build:esm:watch

# Or run the whole library in watch mode if you are working on multiple packages
$ yarn build # Build the whole library
$ yarn link-all # Make all the packages available to link
$ yarn build:esm:watch # All packages are building ES6 modules in watch mode

# In you sample project, you can now link specific packages
$ yarn link aws-amplify @aws-amplify/auth aws-amplify-react
```

You’ll also need to ensure tests work if you’re making bug fixes:

```sh
yarn build 

# Example working on Hub inside of Core:
$ npx lerna exec --scope @aws-amplify/core jest
$ npx lerna exec --scope @aws-amplify/core jest -- -t=Hub --watch
```

These tests are only necessary if you’re looking to contribute a PR. If you’re just playing locally you don’t need them. However if you’re contributing a PR for anything other than bug fixes it would be best to validate that first because depending on the scope of the change.
