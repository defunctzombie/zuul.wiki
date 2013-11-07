The `.zuul.yml` file lives in each project directory and contains per-project test settings.

The following fields are supported

### ui (required)

Identifies the testing framework zuul will use when orchestrating the test harness. Currently supported values: qunit, mocha-tdd, mocha-qunit, mocha-bdd

```
ui: qunit
```

```
ui: mocha-tdd
```

### browsers (required)

List of browsers to test in the cloud. Each entry starts with a `- name` field and must contain a `version` field and an optional `platform` field. If the platform field is omitted, a default platform will be selected.

```
browsers:
  - name: chrome
    version: latest
  - name: safari
    version: latest
```

Specific version of a browser on a specific platform

```yaml
browsers:
  - name: chrome
    version: 28
    platform: Windows XP
```

Range of versions of a browser

```yaml
browsers:
  - name: firefox
    version: 14..latest
```

### server (optional)

This field can point to an optional shell command or javascript file to run as a testing support server. This is used to make testing with real ajax and websocket requests possible. Your command will be run with the `ZUUL_PORT` environment variable set to a port number you MUST use. If your server does not listen on this PORT then your test requests won't be able to reach it.

```yaml
server: ./test/support/server.js
```

I recommend writing simple support servers using [expressjs](http://expressjs.com/). However, any shell command will be run so servers in ruby, python, etc are also supported.