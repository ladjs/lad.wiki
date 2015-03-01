## Creating a new controller

Controllers are placed in `app/controllers`. Using the command line you can easily create a new set of controllers related to the same data model object as follows:

```
eskimo controller projects
```

This creates a few files:

- The controller itself in `app/controllers/projects.js`
- A file that will configure the routes: `routes/projects.js`
- A file to test the controller inside the `test` directory.

The cli program tells you to modify the `routes.js` and add the following:

```javascript
// projects
app.phase(bootable.di.routes('./routes/projects.js'));
```

That line of code is required to load the new routes file for that controller.

## Hitting the database

The generated controller file has a structure like this:

```javascript
exports = module.exports = function(Project) {
  // ...
};
exports['@singleton'] = true;
exports['@require'] = [ 'models/project' ];
```

As you can see it's already prepared to use `Project` objects. If you need to access other data model objects you just need to add them to the `exports['@require']` array and to the `module.exports` function's list of arguments in the same order.

## Rendering templates

Rendering a template is very easy. You just need to use the `res.render()` method provided by express. Eskimo applications are configured to use the `jade` template engine and templates should be located in `app/views`.

```javascript
var options = {
  projects: listOfProjects
};
res.render('projects/list', options);
```

The first argument is the relative path of the template. As you can see you don't need to specify the extension of the file. If we want to render `projects/index.jade` we can even ignore the name of the file and specify only the directory: `res.render('projects', options);`

The second argument is an object with all the parameters that you want to have accessible in your template. In the previous example you could access `projects` in your template.

## Sending objects

If you are writing a REST API you can easily send objects directly to the HTTP client using the `res.json();` method provided by express.

```javascript
res.json({
  projects: listOfProjects
});
```

## Content negotiation

`express` provides a way of implementing HTTP content negotiation based in the `Accept` request header. For example you can render a template or send JSON depending on that. Example:

```javascript
res.format({
  html: function() {
    res.render('home', options);
  },
  json: function() {
    res.json(options);
  }
});
```

## Error handling