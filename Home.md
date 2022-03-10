### The HTTP package
* installed by default with Node
  * provides (high speed, async) http request handling for node.js
  * https://nodejs.org/api/http.html
* #### What is it
  * Absolute basic Web Server protocols
  * Handles and provides tools for http request processing, and http response sending
* #### How do I use it
  * so the HTTP package deals with the HTTP layer, and provides a request and a response object for each incoming http request (on the configured port)
  * to use express, pass a constructed express application to the factory function
  * ```javascript
    {
      let expressApp = require(“express”)();
      expressApp.set(“port”, 80);
      let server = http.createServer(expressApp);
      server.listen(port, "127.0.0.1");
      server.on('error', onError_function);
      server.on('listening', () => { // code that runs once the app is listening, which is likely not much } );
      // in general you will put code to respond to http requests into express router objects
      // https://expressjs.com/en/guide/routing.html
    }
    ```

### The express package
* `npm install --save express`
  * the Express node.js package provides basic tooling for building web server based applications
  * https://www.npmjs.com/package/express-session
* #### What is it?
  * Built in semantics for “routing”, which is just looking at the http request and choosing what to do
  * A clear and simple “middle ware” specification which does two things
    * provides a basic tooling on which to build “plugins”, e.g. express-session, or body compression or express-passport
    * provides a place where an app developer can put arbitrary code
  * Has built in widgets for using “templating languages” to produce html / css etc

### The express-session package
* `npm install --save express-session`
  * express-session uses a cookie to uniquely identify a browser session or a browser device
  * https://www.npmjs.com/package/express-session
* Session management, using cookies, is a fundamental tool used by most websites
  * cookie setting `http only`, secure cookies make it quite difficult for arbitrary code on the internet to sniff about, share or change cookie values - the browser does not give javascript access to `http only` cookies
  * a “session” is set up with some long unique cookie value
  * Then the user is identified by that cookie. On each incoming request, express-session will load data from a database that applies to that session id (e.g. email address to send them a 2FA email)
  * check out the chrome dev-tools `application` tab to see what is going on with cookies (and other data stored by a website on the users' machines)
  * It is also possible to keep information in RAM about a session, between requests, depending on the scenario
cookies can “last” for various amounts of time, including “until the browser window is closed" which is called a `session-cookie`
  * Once the “session” is loaded, a “user” object is added to the request object being passed through the express middleware stack

### The passport.js package
* `npm install --save passport`
  * passport provides express style middleware, and is itself a middleware type container
  * passport "strategies" plug in to `passport` inside `express` and provide a common framework for strategy implementation
* #### concept
  * https://www.passportjs.org/concepts/authentication/
  * ![image](https://user-images.githubusercontent.com/239550/157678418-f1e767f9-776a-4510-8310-606642c776b9.png)
* #### strategies
  * there are many many passport strategies for about every kind of log in you can think of
  * https://www.passportjs.org/packages/


* #### Auth0 Passport Integration
  * https://www.passportjs.org/tutorials/auth0/

### Auth0 Standalone Express Middleware
  * Auth0 is a freemium product
    * analysing the documentation of Auth0 is a good exercise in understanding how "open source" can be used as a funnel to make money. Unlike freemium games, freemium software tools hold valuable time saving or brand empowering tools behind a paywall.
    * Auth0 documentation has improved markedly in the last 24 months. it used to be a minefield of half truths that created frustration in users, with the ever present "paid support" chat box on all the documentation pages.
      * mongodb are probably the worst example I know, currently, of a "free tool" that is designed to be as difficult to use as possible without paying. Their database version upgrade procedure, is... mind boggling convoluted for non-paid users. Their support and documentation is... bare minimum
  * Auth0 Express Middleware
    * https://auth0.com/docs/quickstart/backend/nodejs/01-authorization
    * this is a tutorial on how to build an Auth0 authenticated express application from scratch. Remember that this is designed to be a gateway into paying them money. You may well be able to learn more about the scenario, and do things for free. But maybe you wont. I use Auth0 for projects often. They provide the service they provide.


