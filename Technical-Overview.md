# Technical Overview
This project is bootstrapped with [Create React App](https://github.com/facebook/create-react-app) and TypeScript. It's a static single page application that is hosted using github pages. We use TravisCI for continuous integration and continuous deployment. 

## Installation

First, install the latest stable version of [node](https://nodejs.org/en/download/).

Run the following commands to install the project:

1. `git clone https://github.com/pacific-legal-portal/pacific-legal-lsat.git`
2. `cd pacific-legal-lsat`
3. `npm install`

## Scripts

In the project root directory, you can run:

#### `npm start`

Runs the app in the development mode.<br />
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.<br />
You will also see any lint errors in the console.

#### `npm test`

Launches the test runner in the interactive watch mode.<br />
See the create react app documentation about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

#### `npm run build`

Builds the app for production to the `build` folder.<br />
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.<br />
Your app is ready to be deployed!

## Project Structure

```
pacific-legal-lsat 
│
└────src                       
    └────Assets         # graphics
    └────components     # react components
    └────containers
    └────data           # contains all of the survey content
    └────model          # survey domain model 
```
All configuration files are held in the project root directory. 
