Zuul has builtin support for running your tests via phantomjs allowing for fast test iteration during development using `--phantom` CLI flag.

```
zuul --phantom -- test.js
```

The `--phantom` flag works much like the `--local` flag we saw in the quickstart except that it doesn't require you to open a browser and will report all test results on the command line.

In order for the --phantom flag to function, you will need to install phantomjs as a devDependency for your project as shown in the sample `package.json` file below.

```json
{
  "devDependencies": {
    "zuul": "<zuul version>",
    "phantomjs": "<phantomjs version>"
  }
}
```