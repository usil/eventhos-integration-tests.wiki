You will have a `browserOptions.json` file in the root of this project. Where you can add or remove the options of the browser that selenium executes. Most of those variables should not be touched unless you know what you are doing. The `--headless` option can be removed to not run in it a non headless mode.

### Json example

```json
{
  "arguments": ["--log-level=1", "--headless", "--no-sandbox", "--disable-gpu"]
}
```