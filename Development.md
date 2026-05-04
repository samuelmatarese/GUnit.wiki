# Development

## GUnit.CLI

To install a local version run the following commands. Also ensure that dotnet tools are registered in the PATH.

```
dotnet pack -c Release
```

```
dotnet tool install --global GUnit.CLI --add-source ./bin/Release
```

To uninstall run
```
dotnet tool uninstall -g GUnit.CLI
```
