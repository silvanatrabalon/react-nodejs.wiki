[Proxying API Request in Developmen](https://create-react-app.dev/docs/proxying-api-requests-in-development/)

`npm init react-app myApp`
To tell the development server to **proxy** any unknown requests to your API server in development, add a proxy field to your **package.json**, for example:
`"proxy": "http://localhost:4000"`

This proxies non **text/html** requests through to an alternative back end.
This way, when you **fetch('/api/')** in development, the development server will recognize that it’s not a static asset, and will proxy your request to **"http://localhost:4000/api"** as a fallback.
Keep in mind that proxy only has effect in development (with **npm start**)

We'll pull together a few npm modules that will make it possible to run one command to run our React app and an Express server at the same time so we can proxy to it.

`npm install express --save-dev`

Add the following dependencies to help us run the front end and server together:
* _node-env-run_ - Dominik's module for loading environment variables from a config file in development
* _nodemon_ - for automatically restarting the server when it changes
* _npm-run-all_ - for running multiple npm scripts at the same time
* _express-pino-logger_ and _pino-colada_ - for better server logging

`npm install node-env-run nodemon npm-run-all express-pino-logger pino-colada --save-dev`

Create a file called **.env** in the project directory to store our environment variables. We don't need to add anything to it just yet, but it will be useful later for including any credentials we need for the server, like API keys.

Open **package.json** and in the "scripts" object add a new script to run the server using **node-env-run** and **nodemon**, and also we need a script to run both, the server and the front end, at the same time. We will use **npm-run-all** for this. Since we are going to be running two scripts at the same time we want to use the parallel mode. **npm-run-all** gives us a handy shortcut for this with the **run-p** command.:

`"scripts": {`
   `"server": "node-env-run server --exec nodemon | pino-colada",`
   `"dev": "run-p server start"`
`}`