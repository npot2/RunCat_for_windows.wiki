# Wiki Page 

## Building RunCat_for_windows

Dotnet version 5.0+ is required.

It is available from MS website - https://dotnet.microsoft.com/en-us/download

```
# .NET version
PS RunCat_for_windows> dotnet --version
6.0.201


# Build command example
dotnet publish --output "E:\RunCat_for_windows\RunCat\bin" --runtime win-x64 --configuration Release -p:PublishSingleFile=true --self-contained true
```

![Animation](https://user-images.githubusercontent.com/101606924/158281854-5eb6f680-100b-483e-bc50-ef2b810f9ee2.gif)