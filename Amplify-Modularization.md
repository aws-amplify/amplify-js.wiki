# AWS Amplify Modularization

## Goals
As more and more modules are introduced to AWS Amplify, it became a  necessity to modularize the library into smaller pieces so that users could avoid importing unnecessary parts into their app. The goal of this design is to make AWS Amplify modularized and also keep it backward compatible to avoid breaking changes.

Modular import prevents unnecessary code dependencies are included with the app, and thus decreases the bundle size and enables adding new functionality without the risk of introducing errors related to the unused code.  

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

## Usage

When using modular imports, import a library module:

```js
import Auth from '@aws-amplify/auth';
```

instead of importing the whole library:

```js
import Amplify from 'aws-amplify';
```

## Dependencies

We have a class named `Amplify` in the `@aws-amplify/core` which will be the registry table for all the other modules. Modules will register themselves into `Amplify` class when they are loaded and they can reference other modules through this class.

For example:

```js
@aws-amplify/api/API.ts
// API has a dependency on PubSub.
import PubSub from '@aws-amplify/pubsub';

PubSub.subscribe();

// by using that amplify object
import Amplify from '@aws-amplify/core';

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

We have aws-amplify-react, aws-amplify-react-native and aws-amplify-angular packages which provide UI components and HOCs. In those libraries, importing the whole Amplify library is not a good practice, since we will not benefit from modular imports.

The way to make them work with the modularized version of Amplify is to:
* Define `@aws-amplify/core` as one of the dependencies
* Export module references from `@aws-amplify/core/Amplify`, for example:

```js
import Amplify from '@aws-amplify/core';

const Auth = Amplify.Auth;
```

When the `@aws-amplify/auth` is not imported, `Auth` would be `null` or `undefined`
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

An error will only be thrown when the user clicks the SignIn button and `@aws-amplify/auth` is not imported.

## Performance benchmark

Based on the results of our benchmark testing; modular imports improves First Meaningful Pain (the time required for a web page to display its primary content) by 20% to 32%, depending on the categories imported.

As an example, the following test configuration demonstrates a 26% improvement in First Meaningful Paint metric:
- Sample app was a blank React app using AWS Amplify Authentication category and auth UI components. 
- Two app builds were tested and compared; one with regular AWS Amplify import, and one with only Authentication category imported with modular imports.
- Both apps are deployed to Amazon CloudFront for distribution.
- The script bundles are not compressed or optimized for download.
- We used Chrome Developer Tools to collect performance metrics. 

![perfomance_results](https://i.imgur.com/s8wLuDg.png)

