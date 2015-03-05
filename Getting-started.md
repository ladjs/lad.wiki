## Pre-requisites

Eskimo applications use `mongodb` as main database and `redis` to store session data. So you should have `mongodb` and `redis` installed and running when runnnig an eskimo application.

Eskimo has been tested on Linux and MacOSX. If you are using Windows you should create a virtual machine using the `Vagrantfile` generated when an eskimo application is created.

## Open Source libraries used

Eskimo uses many open source libraries such as:

- `express` as web framework
- `electrolyte` as dependency injection library
- `mongoose` as database library to connect nodejs with `mongodb`
- `jade` as template engine
- `bower` to install frontend dependencies such as `jquery`, `bootstrap`, etc.
- `less` as CSS pre-processor
- `passport` for user authentication. This library supports many authentication mechanisms including Google, Facebook, email+password authentication (known as `local` authentication), etc.
- `helmet` a nodejs module to improve the security of nodejs web applications.
- `winston` as logging library.
- `mocha` as unit testing framework.
- `supertest` for testing express applications.
- It includes `chai` for asserting things in your tests.
- `gulp` as building tool.
- `jshint`: a tool that statically checks your code to find potential coding problems.
- `recluster`: to use all the computational power of your servers and do deploys without downtime.

## Your first application

To create a new eskimo application first install eskimo with `npm install eskimo -g` and then run the following

```
eskimo create appname
```

`appname` will be used as directory name. Right after creating your eskimo application please read the `Readme.md` generated to finish the setup of the application.

This is the file structure created after running that command:

```
<appname>
├── Readme.md
├── Vagrantfile
├── app
│   ├── controllers
│   │   ├── api.js
│   │   ├── forgot.js
│   │   ├── home.js
│   │   ├── reset.js
│   │   ├── signup.js
│   │   └── users.js
│   ├── models
│   │   └── user.js
│   └── views
│       ├── _messages.jade
│       ├── _paginate.jade
│       ├── forgot.jade
│       ├── home.jade
│       ├── layout.jade
│       ├── login.jade
│       ├── my-account.jade
│       ├── reset.jade
│       ├── signup.jade
│       └── users
│           ├── edit.jade
│           ├── index.jade
│           ├── new.jade
│           └── show.jade
├── app.js
├── assets
│   ├── emails
│   │   ├── forgot
│   │   │   ├── html.ejs
│   │   │   └── style.less
│   │   └── welcome
│   │       ├── html.ejs
│   │       └── style.less
│   └── public
│       ├── apple-touch-icon-precomposed.png
│       ├── crossdomain.xml
│       ├── css
│       │   ├── bootstrap.less
│       │   ├── font-awesome.less
│       │   ├── fonts.less
│       │   ├── mixins.less
│       │   ├── style.less
│       │   └── variables.less
│       ├── favicon.ico
│       ├── favicon.png
│       ├── fonts
│       │   ├── glyphicons-halflings-regular.eot
│       │   ├── glyphicons-halflings-regular.svg
│       │   ├── glyphicons-halflings-regular.ttf
│       │   └── glyphicons-halflings-regular.woff
│       ├── img
│       │   └── igloo.png
│       ├── js
│       │   ├── fb-appended-hash-bug-fix.js
│       │   ├── main.js
│       │   └── plugins.js
│       └── robots.txt
├── boot
│   ├── config.js
│   ├── local.js
│   └── policies.js
├── bootstrap.sh
├── bower.json
├── cluster.js
├── etc
│   └── init
│       ├── 01-settings.js
│       ├── 02-middleware.js
│       ├── 03-sessions.js
│       ├── 04-security.js
│       ├── 05-caching.js
│       └── 06-views.js
├── gulpfile.js
├── node_modules
├── package.json
├── routes
│   ├── api.js
│   ├── auth.js
│   ├── home.js
│   ├── my-account.js
│   └── users.js
├── routes.js
└── test
    ├── 01-server.test.js
    ├── 02-users.test.js
    ├── 03-api.test.js
    ├── 04-auth.test.js
    ├── support
    │   └── should.js
    └── utils.js
```

## app.js

The `app.js` file is the starting point of your application. So you can start your application by running

```
node app
```

## MVC

The `app` directory is probably the one that you will use the most. It contains 3 subdirectories: `controllers`, `models` and `views`.

- `controllers` contains the code for your web controllers. By default you have code for common user authentication stuff and common functionality for a REST API. Learn more about [[controllers|Controllers]]
- `models` contains the database model definitions using `mongoose`. By default there is a `user` collection with fields already defined for authentication purposes. Learn more about [[data model objects|Data-model-objects]]
- `views` contains the `jade` templates to render HTML in your web application. There are some common jade templates prefixed with `_` for very common functionality and then by default some templates for user+password authentication.

## Routes

Eskimo creates a `routes` directory with files that match URL patterns with web controllers. A simple routes file is like follows:

```javascript
exports = module.exports = function(IoC) {

  var app = this;
  var controller = IoC.create('controllers/items');

  app.get('/items', controller.list);
  app.get('/items/:id', controller.show);

};

exports['@require'] = [ '$container' ];
exports['@singleton'] = true;
```

## Testing

In the `test` directory you will find some example code for creating unit tests.

Learn more about [[how to test HTTP requests|Testing-HTTP-requests]].

## Configuration

Inside the `boot` directory you will find a `config.js`. If you run your application with `NODE_ENV` set to something (such as `development`, `test` or `production`) then eskimo will load the `config.js` file and will try to find the configuration for that environment (loading the `default` section first).

There is a `local.js` file that included in the `.gitignore` file so it will be ignored when pushing code to your remote git repository. This configuration file is specific to each developer's environment, and will merge on top of all other settings from `config.js` (but only will merge in development environment)

## Boot

When a eskimo application starts it runs all the files located at `appname/etc/init` for configuring things such as the middleware required for expressjs (template engine, security, sessions, etc.).

## Electrolyte

This is the library used for dependency injection. For many js files you will see a similar structure to this one:

```javascript
exports = module.exports = function(Model1, Model2, settings, logger) {
  // ...
}
exports['@singleton'] = true;
exports['@require'] = [
  'models/model1',
  'models/model2',
  'igloo/settings',
  'igloo/logger'
];

```

When a file with this structure is invoked using `electrolyte` it will inject all the dependencies defined in `exports['@require']` and will pass them to the function defined as `module.exports`. This way you don't have to `require` manually every dependency.

Learn more about how to [[use and understand electrolyte|Using-and-understanding-electrolyte]].

As you can see in the example you can inject any model object defined in the `models` directory or you can also get a reference to the `settings` object (that will contain all the configuration loaded using the `config.js` and `loca.js` files) or a `logger` object to log things in your application.

## Gulp

TODO