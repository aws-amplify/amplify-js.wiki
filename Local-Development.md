Developing local requires yarn with yarn workspaces. In general, when contributing, fork the master branch and clone your fork, then from the root directory run:

```
$ git clone git@github.com:aws/aws-amplify
$ cd aws-amplify
$ yarn config set workspaces-experimental true
$ yarn
$ yarn build
$ yarn bootstrap
```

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
If you have an issue with the amazon-cognito-identity-js version not using the correct local one:

```
$ cd packages/amazon-cognito-identity-js
$ yarn link
$ cd ../your-project-directory/
$ yarn link amazon-cognito-identity-js
```

This will ensure you are using the appropriate local link of the package.

To run tests:

```
$ yarn test --scope aws-amplify
$ yarn test --scope aws-amplify-react
```

There is a commit hook that will run the tests prior to committing. Please make sure if you are going to provide a pull request to be sure you include unit tests with your functionality and that all tests are passing.