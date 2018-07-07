# [WIP]

## Visual Studio Code

In your `launch.json` file, you should add the following to your debug target:

- `"symbolOptions.searchPaths": [ "" ]`
- `"justMyCode": true`

An example for an attach target might look like:

```json
{
  "name": ".NET Core Attach",
  "type": "coreclr",
  "request": "attach",
  "processId": "${command:pickProcess}",
  "symbolOptions": {
    "searchPaths": [
      "https://www.myget.org/F/research-institute/symbols/"
    ],
    "searchMicrosoftSymbolServer": false
  },
  "justMyCode": false
}
```