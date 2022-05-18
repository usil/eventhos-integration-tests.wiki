You will have a `testOptions.json` file in the root of this project, you should only change the variables inside `virtualUserSuites`. You can also limit the files to test in the `files` arrays setting the name of the tests files that you want to test.

```
{
  {
  "files": [],
  "virtualUserMultiplier": 1,
  "customColumns": ["Type", "Name"],
  "virtualUserSuites": [
    {
      "skip": false,
      "identifier": "integration-test",
      "files": [],
      "variables": {
        "webUrl": "http://localhost:2110",
        "apiUrl": "http://localhost:2109",
        "pcIP": "${PC_IP}",
        "serverPort": "${TEST_SERVER_PORT}",
        "adminPassword": "${ADMIN_PASSWORD}"
      }
    }
  ]
}
}
```