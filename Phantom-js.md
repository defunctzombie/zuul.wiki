This page explains how to run tests automatically with zuul and phantom-js.

### Edit

Although the below is still a valid approach, in the meantime [zuul-mp][] was published to make this a whole lot easier. So instead of the below you could just do the following to run your tests with phantomjs.

    npm install -g zuul-mp
    zuul-mp --local 3100

**Note**: at this point the steps explained below expect your tests to be runnable via [mocha][]
### Test script

#### run-test

```sh
#!/usr/bin/env sh
 
set -e
 
function clean { 
  echo "taking down zuul test server"
  kill $! 
}
 
trap clean INT TERM ERR
 
# assuming zuul and mocha phantomjs are installed as devDependencies of this module
node_modules/.bin/zuul --local 3100 --ui mocha-qunit -- test/*.js &
node_modules/.bin/mocha-phantomjs http://localhost:3100/__zuul
 
clean
```

Place this script next to your `package.json` and make it executable via: `chmod u+x run-test`

### Kick it off when `npm test` is run

Add the following to your `package.json`

```json
  "scripts": {
    "test": "./run-test",
    "test-dev": "zuul --local 3100 --ui mocha-qunit -- test/*.js"
  },
  "devDependencies": {
    "zuul": "~1.0.2",
    "mocha-phantomjs": "~3.1.6"
  }
```

- `test` is fully automatic and even runs on [travis.ci](https://travis-ci.org/thlorenz/zuul-example/jobs/13827838)
It also takes care of taking down the zuul server when the tests are finished, no matter if the passed or failed.

- `test-dev` will stand up the zuul server and allow you to quickly re-run your tests during development.

[zuul-mp]:https://github.com/thlorenz/zuul-mp
[mocha]:http://visionmedia.github.io/mocha/