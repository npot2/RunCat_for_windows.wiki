# Wiki Page 

## Building RunCat_for_windows

Dotnet version 5+ is required

Is is available from MS website - https://dotnet.microsoft.com/en-us/download

```
PS RunCat_for_windows> dotnet --version
6.0.201


# Build command example
dotnet publish --output "E:\RunCat_for_windows\RunCat\bin" --runtime win-x64 --configuration Release -p:PublishSingleFile=true --self-contained true
```