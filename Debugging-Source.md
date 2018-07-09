# [WIP]

## Visual Studio Code

### Option 1: Symbol Debugging

In your `launch.json` file, you should add the following to your debug target:

#### 1. Add Symbol Server Paths

`"symbolOptions.searchPaths": [ ... ]`

> Array of symbol server URLs (example: http​://MyExampleSymbolServer) or directories (example: /build/symbols) to search for .pdb files. These directories will be searched in addition to the default locations -- next to the module and the path where the pdb was originally dropped to.

JADNC symbols are published to SymbolSource using Appveyor. We also push pre-release packages to MyGet. Depending on which nuget source you're pulling from the symbols server will be one of the following:

- NuGet: https://nuget.smbsrc.net/
- MyGet Pre-Releases: https://www.myget.org/F/research-institute/symbols/

#### 2. Disable JustMyCode

`"justMyCode": false`

> Optional flag to only show user code.

An example for an attach target might look like:

```json
{
  "name": ".NET Core Attach",
  "type": "coreclr",
  "request": "attach",
  "processId": "${command:pickProcess}",
  "symbolOptions": {
    "searchPaths": [
      "https://nuget.smbsrc.net/"
    ],
    "searchMicrosoftSymbolServer": false
  },
  "justMyCode": false
}
```

### Option 2: Cloning the Repo and Attaching

**Can this be done without using `ProjectReference`?**

1. Clone the repo
2. Run your app
3. Attach the debugger from your JsonApiDotNetCore app

