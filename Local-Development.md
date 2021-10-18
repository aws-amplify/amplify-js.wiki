# Development Process

Our work is done directly on Github and PR's are sent to the github repo by core team members and contributors. Everyone undergoes the same review process to get their changes into the repo.

## Setting up for local development

This section should get you running with **Amplify JS** and get you familiar with the basics of the codebase. You will need the latest version of [nodejs](https://nodejs.org/en/) on your system and developing locally also requires `yarn` workspaces. You can install it [here](https://classic.yarnpkg.com/en/docs/install#mac-stable).

Start by, [Forking](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) the main branch of [amplify-js](https://github.com/aws-amplify/amplify-js).

```
$ git clone git@github.com:[username]/amplify-js.git
$ cd amplify-js

$ yarn
$ yarn bootstrap
$ yarn build
```

> Note: Make sure to always [sync your fork](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) with main branch of amplify-js

## Architecture of the codebase

Amplify JS is a monorepo built with `Yarn` and `Lerna`. All the categories of Amplify live within the `packages` directory in the root. Each category inside packages has its own `src/` and `package.json`.

#### Packages inside Amplify JS

- [core](https://github.com/aws-amplify/amplify-js/tree/main/packages/core)
- [cache](https://github.com/aws-amplify/amplify-js/tree/main/packages/cache)
- [auth](https://github.com/aws-amplify/amplify-js/tree/main/packages/auth)
- [api](https://github.com/aws-amplify/amplify-js/tree/main/packages/api)
- [analytics](https://github.com/aws-amplify/amplify-js/tree/main/packages/analytics)
- [storage](https://github.com/aws-amplify/amplify-js/tree/main/packages/storage)
- [interactions](https://github.com/aws-amplify/amplify-js/tree/main/packages/interactions)
- [predictions](https://github.com/aws-amplify/amplify-js/tree/main/packages/predictions)
- [pubsub](https://github.com/aws-amplify/amplify-js/tree/main/packages/pubsub)
- [datastore](https://github.com/aws-amplify/amplify-js/tree/main/packages/datastore)
- [pushnotification](https://github.com/aws-amplify/amplify-js/tree/main/packages/pushnotification)
- [xr](https://github.com/aws-amplify/amplify-js/tree/main/packages/xr)
- [amplify-ui](https://github.com/aws-amplify/amplify-js/tree/main/packages/amplify-ui)
- [aws-amplify-react](https://github.com/aws-amplify/amplify-js/tree/main/packages/aws-amplify-react)
- [aws-amplify-react-native](https://github.com/aws-amplify/amplify-js/tree/main/packages/aws-amplify-react-native)
- [aws-amplify-angular](https://github.com/aws-amplify/amplify-js/tree/main/packages/aws-amplify-angular)
- [aws-amplify-vue](https://github.com/aws-amplify/amplify-js/tree/main/packages/aws-amplify-vue)
- [amplify-ui-components](https://github.com/aws-amplify/amplify-js/tree/main/packages/amplify-ui-components)
- [amplify-ui-react](https://github.com/aws-amplify/amplify-js/tree/main/packages/amplify-ui-react)
- [amplify-ui-angular](https://github.com/aws-amplify/amplify-js/tree/main/packages/amplify-ui-angular)
- [amplify-ui-vue](https://github.com/aws-amplify/amplify-js/tree/main/packages/amplify-ui-vue)
- [amplify-ui-storybook](https://github.com/aws-amplify/amplify-js/tree/main/packages/amplify-ui-storybook)

### Build step:

```
$ yarn build // for building all the packages
$ yarn build --scope @aws-amplify/auth
```

### Testing:

```
$ yarn run test --scope @aws-amplify/auth
$ yarn run test --scope @aws-amplify/ui-components
```

> Note: There is a commit hook that will run the tests prior to committing. Please make sure if you are going to provide a pull request to be sure you include unit tests with your functionality and that all tests pass.

### Test in a local sample app

#### Yarn Linking
The best way to develop locally and test is to link the individual package you’re working on and run lerna in watch mode.

Run watch mode while editing (auth for example):

```
$ npx lerna exec --scope @aws-amplify/auth yarn link
$ npx lerna exec --scope @aws-amplify/auth yarn build:esm:watch
```

Or run the whole library in watch mode if you are working on multiple packages

```
$ yarn build # Build the whole library
$ yarn link-all # Make all the packages available to link
$ yarn build:esm:watch # All packages are building ES6 modules in watch mode
```

In you sample project, you can now link specific packages

```
$ yarn link @aws-amplify/auth
```

These tests are only necessary if you’re looking to contribute a Pull Request. If you’re just playing locally you don’t need them. However if you’re contributing a Pull Request for anything other than bug fixes it would be best to validate that first because depending on the scope of the change.

**Using the setup-dev:react-native script to work with React-Native apps**

> Note: All the below commands to be run from the local amplify-js library root

To develop locally alongside a React-Native app, make sure to,

1. Finish the build steps mentioned in the section: `Setting up for local development`

2. Install the dev dependency package : `wml`

```
npm install wml --save-dev
```

3. Add the wml src folder to watchman.

```
watchman watch node_modules/wml/src
```

4. Run the below command in the root of the amplify-js local repository with a package name (auth for example):

```
npm run setup-dev:react-native -- --packages @aws-amplify/auth --target ~/path/to/your/rn/app/root
```

> Note: This script runs a continious job in the newly opened tabs to watch, build and copy the changes unlike the usual linking method.

The options `--packages` is used to specify single or multiple package names and the `--target` option is used to specify the path to your sample React-Native app.
Optionally, you can use the shorthands flags `-p` and `-t` for packages and target path respectively.

> All scoped packages must be prefixed by `@aws-amplify/` . For example: `@aws-amplify/auth`

To develop multiple/all packages, provide the package names separated by a comma or the flag `--all` or `-a`:

```
npm run setup-dev:react-native -- --packages @aws-amplify/auth,aws-amplify-react-native --target ~/path/to/your/rn/app/root
npm run setup-dev:react-native -- --all --target ~/path/to/your/rn/app/root
```

> Note: `--` right after the script name is important to provide the flags with their values.

**Debugging problems with the `setup-dev:react-native` script**

- If the WML command does not do anything after adding the links, watch it's src file using watchman. run the below from the root of this repository:

  ```
  watchman watch node_modules/wml/src
  ```

- When using VScode, for the script to open a new terminal and tabs you will need to provide the editor accessiblity permissions.

#### Verdaccio

Verdaccio is a lightweight private npm proxy registry built in Node.js. Install [Verdaccio](https://verdaccio.org/docs/en/installation). You can setup veradaccio to publish packages locally to test the changes.

To publish in Verdaccio, start a verdaccio instance and then,

```
npm set registry http://localhost:4873/
yarn lerna publish --skip-git --force-publish
```

To publish a local version of a specific package,

```
cd packages/<category>
npm publish --registry http://localhost:4873 (http://localhost:4873/)
```

Once you are done with Verdaccio, you can reset to npm registry by doing,

```
npm set registry https://registry.npmjs.com/
```


Check out our Contributing Guidelines for more info - https://github.com/aws-amplify/amplify-js/blob/main/CONTRIBUTING.md