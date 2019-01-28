# For Coupled Apps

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
