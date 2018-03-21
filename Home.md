# Welcome to the github-battle wiki!

## Steps to setup a React JS project without using _create-react-app_
1) make a project directory
2) change to directory and run command - ```npm init```
3) install react and react-dom - ```npm install --save react react-dom```
4) install dev dependencies - ```npm install --save-dev babel-core babel-loader babel-preset-env babel-preset-react css-loader style-loader html-webpack-plugin webpack webpack-dev-server```
5) for webpack v4 also run - ```npm install --save-dev webpack-cli```
6) create an _App_ folder and create _index.js, html and css file_.
7) create a _webpack.config.js_ file. check the repo for sample.
8) in _package.json_, add a new property named _'create'_ under scripts with a value of _'webpack'_. 
9) add a section 'babel' as follows - _"babel" : { "presets" : ["env", "react"]}_. _env_ - transpiles latest JS code , _react_ - transpiles react code. **without this the react code will not compile.**
10) run the command - ```npm run create``` . the dist folder will be created with the final output.
11) run command to install webpack-dev-server to enable continuous changes being reflected in browser without running npm run create repeatedly. ```npm install --save-dev webpack-dev-server```
12) in _package.json_, under 'scripts' add ```'start':'webpack-dev-server --open'```