Eskimo uses `mocha` as testing framework and it also comes with `supertest` which is a module that lets you test your express application easily.

## A basic GET request

A basic GET request can be tested like this:

```javascript
request
  .get('/projects')
  .accept('application/json')
  .expect(200, done);
```

If you want to inspect the response body you can extend your test like this:

```javascript
it('tests a basic HTTP request', function(done) {
  request
    .get('/projects')
    .accept('application/json')
    .expect(200)
    .end(function(err, res) {
      if (err) return done(err);
      // inspect res.body
      done();
    })
})
```

## Sending querystring params

For sending querystring parameters you can do that manually to build the whole URL or you can just specify the base URL and then use the `.query()` method as follows:

```javascript
request
  .get('/projects')
  .query({ foo: 'bar' })
  .accept('application/json')
  .expect(200, done);
```

## Sending forms vs sending JSON

You can test POST request and either send JSON or simple POST forms. You will use `.send()` for both and by default `supertest` sends JSON. Example:

```javascript
request
  .post('/projects')
  .accept('application/json')
  .send({ foo: 'bar' })
  .expect(200, done);
```

If you want to send just a simple POST form then you can do that using `.type('form')`

## Setting HTTP headers

You can set HTTP headers using the `.set()` method:

```javascript
request
  .post('/projects')
  .set('X-API-Key', 'foobar')
  // ...
```

## Multipart requests

You can upload files using `.attach()`.

```javascript
request
  .post('/projects')
  .field('foo', 'bar')
  .attach('picture', path.join(__dirname, 'assets', 'patient.jpg'))
  // ...
```

In this case you need to use `.field()` to send other fields in the request body as you see in the example.