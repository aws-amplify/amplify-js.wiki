# Amplify modularization

## Goals
As more and more modules are introduced into Amplify, it is necessary to modularize the library into smaller pieces so that users could avoid importing unnecessary parts into their app. The goal of this design is to make Amplify modularized and also keep it backward compatible to avoid breaking changes.

## Architecture
![](https://github.com/aws/aws-amplify/blob/master/docs/media/images/amplify_dependency.png)

Amplify will act as a wrapper around those packages:
```
@aws-amplify/auth
@aws-amplify/analytics
@aws-amplify/api
@aws-amplify/storage
@aws-amplify/pubsub
@aws-amplify/core
```

## Dependencies
We have a class named `Amplify` in the `@aws-amplify/core` which will be the registry table for all the other module. Modules will register themselves into that class when they are loaded and they can reference other modules through this class.

For example:
```js
@aws-amplify/api/API.ts
// API has a dependency on PubSub.
import PubSub from '@aws-amplify/pubsub';

PubSub.subscribe();

// by using that amplify object
import { Amplify } from '@aws-amplify/core';

if (Amplify.PubSub && typeof Amplify.PubSub.subscribe === 'function') {
    Amplify.PubSub.subscribe();
} else {
    // PubSub module is not installed in your app!
}
```

#### @aws-amplify/core/src/Amplify.js:
```js
export default class Amplify {
    private static _modules = [];
    private static _config = {};

    // register the module into Amplify
    static register(module) {
        this._modules.add(module);
        module.configure(this._config);
        Amplify[module.getModuleName()] = module;
    }

    static configure(config) {
        Object.assign(this._config, config);
        this._modules.map(module => {
            module.configure(this._config);
        });
    }
}
```

#### @aws-amplify/pubsub/src/index.ts:
```js
import PubSubClass from './PubSub';
import Amplify from '@aws-amplify/core';

const instance = new PubSubClass();
Amplify.register(instance);

export default instance;
```

## Apply modularized Amplify to other packages
For now We have aws-amplify-react, aws-amplify-react-native and aws-amplify-angular which provide UI components and HOCs. When using those libraries we will import the whole Amplify library which is not a good practice. The way to make them work with the modularized version of Amplify is to:
* Define `@aws-amplify/core` as one of the dependencies
* Export module references from `@aws-amplify/core/Amplify`, for example:
```js
import { Amplify } from '@aws-amplify/core';

const Auth = Amplify.Auth;
```
  When the `@aws-amplify/auth` is no imported, `Auth` would be `null` or `undefined`
* Check if the module is imported before using any method from the module:
```js
// in aws-amplify-react/src/Auth/SignIn.jsx
    signIn() {
        const { username, password } = this.inputs;
        if (!Auth || typeof Auth.signIn !== 'function') {
            throw new Error('No Auth module found, please ensure @aws-amplify/auth is imported');
        }
        Auth.signIn(username, password)
            // ...
        })
        .catch(err => {
            // ...
        });
    }
```
   The error will only be thrown when the user clicks the SignIn button and `@aws-amplify/auth` is not imported.

## how to test locally
* Fork the branch: https://github.com/aws/aws-amplify/tree/version-1.0.0
* Start the verdaccio, you can follow https://w.amazon.com/bin/view/AWS/Mobile/Amplify/#HRunbooks and search for `use verdaccio`
* Run:
```
$ yarn && yarn bootstrap
$ yarn build
```
* Now you can build and publish the module to verdaccio you want to test with.
* You can either use those modularized packages or you can just install `aws-amplify` which will install all the modularized packages.
* `aws-amplify-react` is now also modularzied so that it doesn't depend on the `aws-amplify` but `@aws-amplify/core`. You would need to import for example: `@aws-amplify/auth` first before you are able to use `withAuthenticator`. Be sure to import those modules prior to `aws-amplify-react`.