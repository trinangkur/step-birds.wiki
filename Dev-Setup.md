# Required tools:

1. Node JS (version: 12.13.1) [Download link](https://nodejs.org/dist/v12.13.1/node-v12.13.1.pkg) 
2. VS code [Download link](https://code.visualstudio.com/docs/?dv=osx)

## Dependencies:

**express** : For backend server

**node-fetch** : For fetching data from server

**pug** : For html templating

**cookie-parser** : For parsing cookie

**sqlite3** : For database driver

## Dev Dependencies:

**mocha** : For unit test

**supertest** : For server test

**nyc** : For checking test coverage

**eslint** : To maintain dev Style guide

**sinon** : To mock functions during test

## For Style Guide:
**eslint** : [file link](https://github.com/trinangkur/step-birds/blob/master/.eslintrc.json)

### For installing packages:
````
npm install
````

### For running tests:
````
npm test
````

    
### For setting up your pre commit and pre push hooks:
````
chmod +x ./bin/setup.sh

./bin/setup.sh
```` 
