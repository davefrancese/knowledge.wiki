# Deploying MERN Stack - Coupled

- In index.js for the express server be sure your port is set to:
```javascript
const PORT = process.env.PORT || 8000;
```
- Also in the server package.json be sure you are telling what engines to run:
```javascript
"engines": {
    "node": "8.1.1",
    "npm": "5.0.3"
  },
  "scripts": {
    "start": "..."
```
- Also in package.json in the server directory set your start scripts:
```javascript
"scripts": {
    "start": "node index.js",
    "server": "nodemon index.js",
    "client": "npm run start --prefix client",
    "dev": "concurrently \"npm run server\" \"npm run client\"",
    "heroku-postbuild": "NPM_CONFIG_PRODUCTION=false npm install --prefix client && npm run build --prefix client"
  }
```
- Be sure to have a .gitignore file to exclude all dependencies
- Commit and push all code to git repo
- Using Heroku CLI, in your terminal, login into Heroku
```
$ heroku login
```
- This will prompt for your credtials
- When logged in, to create a new app simply type:
```
$ heroku create nameOfYourNewHerokuAppHere
```
- Heroku then will give you two links. One is to the actual URL where your app will live. The second is the git repo that Heroku uses to build your app to display it at the first URL. Copy the second URL (the one that starts with git.heroku) and in your terminal add heroku as a remote branch for your main git repo.
```
$ git remote add heroku <PASTE HERE THE GIT.HEROKU URL>
```
- If you see 'fatal: heroku already exists' Don't worry continue on.
- Finally push your code to Heroku
```
$ git push heroku master
```

