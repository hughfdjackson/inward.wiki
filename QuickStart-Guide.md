# Installation

To use Inward in your project: 

```bash
npm install inward --save
```

# Creating your first Server, and running it

There's not much to do to create a server: 

```javascript
var http = require('http'); // require the internal node http module
var Inward = require('inward'); // require inward
var Response = Inward.Response; // Response contains constructors for responses for us to use in our handler
var Route = Inward.Route; // Route contains constructors for defining the server's routes 

// A handler is just a function taking a Request object, and returning a Response object. 
// 
var pingPongHandler = function(request){ 
  return Response.OK('pong');
};

var server = Inward.Server({ 
  routes: [
    // Whenever we recieve a HTTP GET to /ping, reply with 'pong', (status: 200 OK)
    Route.Get('/ping', pingPongHandler)  
  ]
});

// Finally, we just need to run the server:
Inward.runWith(server, http.createServer, 8080);
```

# Writing Routes

-- TODO

# Writing Middleware

-- TODO