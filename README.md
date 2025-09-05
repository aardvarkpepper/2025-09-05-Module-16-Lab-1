## Reflection

1.  CORS Explained: In your own words, explain what a CORS error is and why it occurs in a typical MERN stack application with separate client and server repositories. Describe two different strategies a developer could use to resolve CORS issues during local development.

When a browser request is made to a different domain, information is added to the request.  The receiving server sees the request is not from within the server, so may deny the request.  This is the Cross Origin Resource Sharing error.

Developer should modify what information may be accepted, possibly with npm 'cors' package.  Alternately, set up a proxy typically in package.json, though proxies are limited to development environments (not production).


2.  Environment Management: Why is it considered a bad practice to hardcode API URLs directly into client-side React code? Explain how environment variables (.env files) help solve this on both the client (REACT_APP_...) and server (dotenv package).

Hardcoding anything means code can't be reused and can't handle dynamic data.  For server, store paths in variables in .env file and retrieve using npm dotenv, then anyone that wants to make changes in their own copies can specify their own variables in their own .env file.  Client-side same process, except variables have special requirements e.g. prefixed with REACT_APP using Create React App, or different requirements for different builds.


3.  Data Fetching Trade-offs: The lessons covered both the native fetch API and the axios library for making API requests. Based on the resources and your own understanding, describe one key advantage of using axios over fetch for a complex application.

Axios, like any package, uses compact documented pre-written code to handle known behaviors, including generating headers, abbreviated syntax for writing code faster, built-in request cancellation instead of requiring AbortController and so on.  However, Axios is *also* compatabile with more browsers as it uses XMLHttpRequest under the hood.