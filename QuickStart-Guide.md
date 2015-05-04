# Installation

To use Inward in your project: 

```bash
npm install inward --save
```

# Creating your first Server, and running it

There's not much to do to create a server: 

```javascript
var Inward = require('inward');
var Response = Inward.Response; // contains constructors to use in our route handler
var Route = Inward.Route; // contains constructors for creating routes

// A handler is just a function that takes a Request, and returns a Response
var pingPongHandler = function(request){ 
  return Response.OK('pong');
};

var server = Inward.Server({ 
  routes: [
    // Whenever we recieve a HTTP GET to /ping, reply with 'pong'
    Route.Get('/ping', pingPongHandler)  
  ]
});

// Finally, we just need to run the server:
Inward.runHttp(server, 4000);
```

To test it out: 
```bash
$ curl "http://localhost:4000/ping" -D -
HTTP/1.1 200 OK
Date: Mon, 04 May 2015 16:34:27 GMT
Connection: keep-alive
Transfer-Encoding: chunked

pong
```

As you can see, Inward doesn't add anything to your headers.  That'll be the role of middleware - which we'll get to later.  You are the head honcho of your headers - it isn't Inward's business to give you defaults you might not like.

# Creating a 404 route

You might wonder what happens if we curl a route *other* than the one we defined above.

```bash
$ curl "localhost:4000/not-a-real-route" -D -
HTTP/1.1 404 Not Found
Date: Mon, 04 May 2015 16:36:40 GMT
Connection: keep-alive
Transfer-Encoding: chunked
```

Ah - we get a 404.  Again, because Inward is trying to get *out* of your way, it's the plainest 404 response it could be.  Let's create a route to handle that, so we can give the 404 our own flavour: 

```javascript
var pingPongHandler = function(request){
    return Response.OK('pong');
};

// a handler that returns 404 for any request
var handle404 = function(request){
    // Adding html as the body for our request, and setting the headers
    return Response.NotFound('<h1>Whoopsie - the page you\'re looking for has gone AWOL</h1>')
        .setIn(['headers', 'Content-Type'], 'text/html');
};

var server = Inward.Server({
    routes: [
        Route.Get('/ping', pingPongHandler),
        Route.Any('*', handle404)
    ]
});

Inward.runHttp(server, 4000);
```

You can see that we can still reach our `/ping` endpoint - this is because incoming requests try each route in order - and uses the handler of the first route that matches.  

```bash
$ curl "localhost:4000/ping" -D -
HTTP/1.1 200 OK
Date: Mon, 04 May 2015 16:42:05 GMT
Connection: keep-alive
Transfer-Encoding: chunked

pong
```

If we look for a route that doesn't exist, though, we get our 404 response: 

```bash
curl "localhost:4000/not-a-real-route" -D -
HTTP/1.1 404 Not Found
Content-Type: text/html
Date: Mon, 04 May 2015 16:53:23 GMT
Connection: keep-alive
Transfer-Encoding: chunked

<h1>Whoopsie - the page you're looking for has gone AWOL</h1>
```

How does that work? Let's break down the 404 Route we created: 

```javascript
Route.Any('*', handle404)
```

* `Route.Any` creates a router that will match against any method - `GET`, `PUT`, `POST`, `DELETE`, whatever!
* The `'*'` path matches against *any* incoming url path.

In short, this route will catch everything that isn't matched in any of the above routes.

But what about that weird handler function (you may or may not be asking)?? Let's take another look at that:

```javascript
var handle404 = function(request){
    return Response.NotFound('<h1>Whoopsie - the page you\'re looking for has gone AWOL</h1>')
        .setIn(['headers', 'Content-Type'], 'text/html');
};
```
The thing to understand here is that all Responses are [immutable.js Maps](https://github.com/facebook/immutable-js#getting-started) - the immutable version of a plain old javascript object.

You can see this in the REPL: 

```bash
$ node
> var Response = require('inward').Response;
undefined
> Response.NotFound('<h1> Not Found </h1>')
Map { "statusCode": "404", "statusMessage": "Not Found", "headers": Map {}, "body": "<h1> Not Found </h1>" }
```

Map's have [lots of methods]() available on them - in our case, we used the `.setIn` method, which allows you to set a property on a child object - in our case, we want to set a property on the nested "headers" Map:

```bash
> Response.NotFound('<h1> Not Found </h1>').setIn(['headers', 'Content-Type'], 'text/html')
Map { "statusCode": "404", "statusMessage": "Not Found", "headers": Map { "Content-Type": "text/html" }, "body": "<h1> Not Found </h1>" }
```

Note that `setIn` (in spite of its name) doesn't update the object it's called on, it creates a new object that has the change applied to it.  This might seem strange if it's new to you but it's the core of using immutable data.  

# Hello {insert name here}!

Of course, we expect to be able to do lots more with our servers - such as look at parts of the url, and use information in there to create a response. Just like you'd do with an express.js app, we can do with with Inward:

```javascript
var server = Inward.Server({ 
  routes: [
    Route.Get('/hello/:name', function(request){ 
      return Response.OK('hello ' + request.getIn(['params', 'name']));    
    })
  ]
});

Inward.runHttp(server, 4000);
```

If you run this, and use curl to test it out, you'll find we can use lots of different urls, each being processed by the same handler: 

```bash
$ curl "http://localhost:4000/hello/reader"
hello reader
$ curl "http://localhost:4000/hello/world"
hello world
```

If we look at the Route code, we can see how this works:

```javascript
// Route.Get will match to any HTTP GET request, so long as the paths match up too
// '/hello/:name' defines a routing pattern.  
// Any section that starts with `:` is a placeholder-name, which will match any url section.  If it matches, that section will be added to the params Map, that's available on the request object.
Route.Get('/hello/:name', function(request){ 
  return Response.OK('hello ' + request.getIn(['params', 'name']));    
});
```

# Writing Middleware

It's common practice in web dev to set up 'middleware' - layers of logic that are applied before a handler is called.  This helps us keep our handlers free from access logging, parsing, authentication & authorisation, metrics collecting and many other concerns. 

Keeping it out of the handler also means that we can reuse these components with any number of handlers - you could even put them in their own repositories to share across many projects!

In Inward, middleware is just a function that takes a handler, and wraps it in some before and/or after steps.

## Access Logging

Creating a simple logger that prints something to the console whenever a request comes in.

```javascript
var Middleware = Inward.Middleware;

var isoDate = function(){
    return (new Date()).toISOString();
};

// We want the middleware to run *before* the handler runs,
// so we'll use the `before` helper function.
var accessLogging = Middleware.before(function(request){
    var logString = [isoDate(), request.get('method'), request.get('path')].join(' ');
    console.log(logString);

    // we leave the request untouched - just pass it on to the next processing step
    return request;
});


var pingPongHandler = function(request) {
    return Response.OK('pong');
};

var server = Inward.Server({
    routes: [
        // In addition to the ping pong handler, we're adding logging here too
        Route.Get('/ping', accessLogging(pingPongHandler))
    ]
});

Inward.runHttp(server, 4000);
```

Whenever we get a `/ping` request, we'll something like this in the console:

```bash
2015-05-04T20:53:28.086Z GET /ping
```

If we wanted, instead, to log the statusCode or statusMessage, we could use `after` middleware instead: 

```javascript
var accessLogging = Middleware.after(function(response){
    var logString = [isoDate(), response.get('statusCode'), response.get('statusMessage')].join(' ');
    console.log(logString);
    
    return response;
});
```

Whenever we get a `/ping` request, we'll something like this in the console:

```bash
2015-05-04T20:54:22.055Z 200 OK
```

Of course, in the real world, both of these are useless!  You really want both of these pieces of data - and, if possible, the total time that the request took.  For that, we can use `Middleware.wrap`.  

```javascript
var accessLogging = Middleware.wrap(function(handler, request){ 
  var startTime = Date.now();

  return handler(request) // handler returns a Promise
    .then(function(response){  
       var timeRequestHasTaken = Date.now() - startTime;
       var logString = isoDate() + ' : ' request.get('path') + ' : ' 
                     + response.get('statusCode') + ' ' + response.get('statusMessage') + ' '
                     + timeRequestHasTaken + 'ms'
       console.log(logString);

       return response;
    });
});
```

We should see something like this in the console:

```bash
2015-05-04T20:55:49.902Z /ping 200 OK 1ms
```

Far better!  