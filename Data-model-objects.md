## Creating new data model objects

You can create new data model objects using the command line:

```
eskimo model <name>
```

This will create a new javascript file under `app/models`. This data model is ready to use anywhere you are using `electrolyte` dependency injection. For example if your new collection is called `project` in a controller you can add `models/project` to the `exports['@require']` section and add it as argument in the `module.exports` function. Example:

```javascript
exports = module.exports = function(Project, settings, logger) {
  // ...
}
exports['@singleton'] = true;
exports['@require'] = [
  'models/project',
  'igloo/settings',
  'igloo/logger'
];
```

## Fields, references and nested data models

The most important part of the data model file is where you define the schema:

```javascript
var Project = new mongoose.Schema({
  name: {
    type: String,
    required: true
  }
});
```

You can add more fields to your data model object. As you see you will need to specify the `type` that could be `String`, `Number`, `Date`, etc. You can also specify if the field is `required` (like in the example), `unique` and you can also specify a `default` value using a literal value (such as `true`, `0`, etc.) or a function (such as `default: Date.now`).

If you only need to specify the `type` you can just write `fieldname: <type>` instead of `fieldname: { type: <type> }`.

You can also create references to other objects using `ObjectId` as `type` and specifying the name of the referenced collection using `ref` (see below). And you can also nest fields so your object doesn't need to be "flat". A complete example here:

```javascript
var ObjectId = mongoose.Schema.Types.ObjectId

var Project = new mongoose.Schema({
  name: {
    type: String,
    required: true
  },
  description: String, // short way of defining a field
  api_token: {
    type: String,
    unique: true // unique
  },
  stats: { // nested 
    teammates: {
      type: Number,
      default: 0 // default value
    },
    sessions: {
      type: Number,
      default: 0 // default value
    }
  },
  owner: { // reference
    type: ObjectId,
    ref: 'User'
  }
});
```

In order to let mongoose know when a nested field has changed you will need to mark it as modified first using `obj.markModified(field)`. For example:

```javascript
project.stats.teammates++
project.markModified('stats')
project.save(function(err) {
  // ...
})
```

## Querying

To make a query you will use `SchemaName.find()`:

```javascript
var query = { state: 'VT', gender: 'female' };
User.find(query, function(err, users) {
  // returns all female users living in Vermont
})
```

If you are sure your query will return either one result or none you can use `SchemaName.findOne()`:

```javascript
var query = { email: 'user@example.com' };
User.findOne(query, function(err, user) {
  // returns either the user with the given email address or undefined
})
```

If you want to fetch also some referenced object you will use `populate()`. For example in our `Project` class we have a reference to the `owner` user. If you make a query that fetches also that object you will do the following:

```javascript
var query = { api_token: 'xxxxx' };
Project.findOne(query).populate('owner').exec(function(err, project) {
  // 
})
```

You can call `.populate()` several times if you want to populate more than one reference.

## Creating objects

To create a new object you will use `SchemaName.create()`. Example:

```javascript
var options = {
  name: 'My project',
  description: 'A description',
  api_token: '1234ABCDEF'
}
Project.create(options, function(err, project) {
  // project created!
})
```

## Updating objects

Updating an object is easy. You just need to make the changes you want and call `obj.save()`.

```javascript
var query = { api_token: 'xxxxx' };
Project.findOne(query, function(err, project) {
  project.name = 'New name';
  project.save(function(err) {
    // project updated!
  })
})
```

## REST output

If you are returning objects in a web controller using `res.json(objects)` you can define which fields are present in the output and which ones not. For example if you are returning an array of users you will probably want not to return all the information since there could be private information of the user in some fields. Eskimo includes the `mongoose-json-select` plugin that let you define which fields should be ignored when returning a JSON response in your REST API. Take a look for example to what the `User` data model ignores:

```javascript
User.plugin(jsonSelect, '-salt -hash -reset_token -reset_at');
```

## Virtual fields

Virtual fields are fields that data model object have but that are not stored in mongodb. A good example is the default `User` data object:

```javascript
User.virtual('full_name').get(function() {
  var user = this;
  return util.format('%s %s', user.name, user.surname);
});
```

Instead of concatenating `name` and `surname` all over the code, this creates a virtual `full_name` field that returns the concatenation of the two fields without storing redundant information in the database.

## Static methods

With mongoose you can also add methods to your data model schemas. This is useful for repetitive tasks. For example imagine that you have a `Stat` schema to store statistics and you need to use it in several parts of the application with a similar functionality: find a stats object for a given criteria, update it if exists incrementing a metric or create a new object if there was no stats object for that criteria. This could be an example:

```javascript
Stat.statics.increment = function(criteria, callback) {
  var stats = this
  stats.findOne(criteria, function(err, stat) {
    if (err) return callback(err)
    if (!stat) {
      // create a new one...
    } else {
      // update this one...
    }
  })
})
```

And you can use this method like this everywhere you want:

```javascript
Stat.increment({ key:'projects-created' }, callback)
```

## Hooks

Mongoose objects allow you to define hooks to do something before or after some event in the life cycle of an object/document. For example you can do something before an object is saved. You can use `this` to access the properties of the object and you can even use `this.isNew` to know if the object is being inserted or updated.

```javascript
Project.pre('save', function(next) {
  if (this.isNew) {
    this.apiKey = require('crypto').randomBytes(32).toString('hex');
  }
  next();
})
```

You can learn more about hooks [in the mongoose documentation](http://mongoosejs.com/docs/middleware.html)