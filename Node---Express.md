# Building a Basic Server
[You must have Node installed](https://nodejs.org/en/)

In the terminal make a new directory

```
mkdir my-new-project
```
cd into the folder and initialize npm
```
npm init -y
```
The y flag says yes to all the questions it asks about how you want certain key/value pairs to read in your package.json file, however if you would like to modify these you can simply leave off the flag or if you already ran npm init -y open an IDE and open up package.json and modify it manually.

Now that npm is ready to go, let's install Express to get a server up and running with only a few lines of code. In your terminal install express.
```
npm i express
```
Now in the package.json file it reads that our entry point for our server is at index.js, but we haven't made one yet. Let's do that now.
```
touch index.js
```
You can also do this in the IDE, file > new file > index.js

In index.js we need to import express and use it.

```javascript
const express = require('express');
const app = express();
```
Now we have brought in express with the require statement and we are ready to use express with our variable we called app.

Now we can run our server and tell it which port to listen on. Let's listen on port 3000.
```javascript
const PORT = 3000;

app.listen(PORT, () => {
  console.log(`Listening on port ${PORT});
}
```
Now we have a server ready for routes.

In the terminal npm install nodemon so you don't have to refresh the browser everytime you make a change in your app.
```
npm i nodemon -g
```
Then you can just run nodemon in your project file and then navigate in your browser to localhost:3000

```
nodemon index.js
```
Nodemon automatically finds index.js so you could leave index.js off, but it begins running the server, in this case, at port 3000

At localhost:3000 you should see: Cannot GET/

That just means we haven't added any routes yet and have nothing to serve up to the route: /
