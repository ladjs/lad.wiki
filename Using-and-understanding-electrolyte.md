Eskimo uses `electrolyte` extensively. Each model and controller uses `electrolyte` so understanding it is important.

## File/module structure

The structure of a file prepared to be used by `electrolyte` is as follows:

```javascript
exports = module.exports = function(/* injected dependencies */) {

  // main code here

  return whateverYouWantToExport;

};

exports['@singleton'] = true;
exports['@require'] = [ /* names of injected dependencies */ ];
```

With this structure `electrolyte` will load the file and run the exported function passing all the dependencies as parameters. Then whatever you return in that function will be what is injected to other files that `@require` this module as dependency.

## Eskimo setup

Eskimo initializes `electrolyte` in the `app.js` file:

```javascript
IoC.loader(IoC.node(path.join(__dirname, 'boot')));
IoC.loader('igloo', require('igloo'));
IoC.loader('controllers', IoC.node(path.join(__dirname, 'app', 'controllers')));
IoC.loader('models', IoC.node(path.join(__dirname, 'app', 'models')));
```

With this configuration for example you can load/inject any model with `models/<filenameWithoutExtension>`.

## Example: creating a directory of services

Let's add a new `services` directory to our app where we'll put files prepared to be loaded by `electrolyte`. Then we will be able to use those modules from any controller or model or any other file loaded with `electrolyte`. In this example we add the following line to the initialization code in `app.js`:

```javascript
// other IoC.loader() calls here
IoC.loader('services', IoC.node(path.join(__dirname, 'app', 'services')));
```

With this configuration now we can create new modules under the `app/services` directory (that you should create) and inject any of those files using `services/<filenameWithoutExtension>`

So let's for example create a new file called `app/services/payments.js` and put this code:

```javascript
exports = module.exports = function(settings) {

  var stripe = require('stripe')(settings.stripe.key);

  function createCharge(/* params */) {
    // code here
  }
  

  return {
    createCharge: createCharge
  };

};

exports['@singleton'] = true;
exports['@require'] = [ 'igloo/settings' ];
```

This module would use `stripe` as payment gateway and it requires some configuration (an API key). What we can do is to get that information from the configuration file instead of hardcoding it. To do that in the example we have injected `igloo/settings` and we need a `stripe` object with a `key` field in the configuration. So the `boot/config.js` file will look like this:

```javascript
// requires here
exports = module.exports = function() {

  return {

    defaults: {
      /* many configuration settings here */
      stripe: {
        key: 'YOUR_DEVELOPMENT_STRIPE_API_KEY',
      }
    },

    production: {
      /* many configuration settings here */
      stripe: {
        key: 'YOUR_PRODUCTION_STRIPE_API_KEY',
      }
    }
  }
}

exports['@singleton'] = true;
```

Now that we have created our new service module and it has its configuration in place we just need to inject it wherever we need it. We can modify a controller and add it as a new dependency:

```javascript
exports = module.exports = function(Project, payments) {

  function createProject(req, res, next) {
    // some code here
    payments.createCharge(...); // we can use the exported function here!
    // more code here
  }

  // more functions here

  return {
    createProject: createProject,
    // more functions here
  }

};
exports['@singleton'] = true;
exports['@require'] = [ 'models/project', 'services/payments' ];
```

And that's it!

## Using modules from your tests

Sometimes (for example in a test file) you will need to load one of those modules prepared to be loaded with `electrolyte` and you cannot just require them using the regular `require()` function. What you can do is the following:

```javascript
var app = require('../app'); // required to configure electrolyte
var IoC = require('electrolyte'); // require electrolyte itself

var User = IoC.create('models/user'); // require the module you need
```
