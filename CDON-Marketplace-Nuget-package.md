# Installation

CDONMarketplace is available on NuGet. Use the package manager console in Visual Studio to install it:
```
Install-Package CdonMarketplace -Version 2.0.0-alpha6
```

If you're using .NET Core, you can use the dotnet command from your favorite shell:
```
dotnet add package CdonMarketplace
```

If you're using Paket with an F# project, use this command:
```
paket add CdonMarketplace --project /path/to/project.fsproj
```

# API-Support
Please note that CDON *does not* employ semantic versioning for their APIs. The Order-API has not received a version update in years and the Product API only changes its version arbitrarily. CDON has and will refer to two or three different versions of the Product API as 4.9.0 for example.

The CDONMarketplace Nuget package versions follow [Semantic Versioning](https://semver.org/).

| CDONMarketplace Nuget Package version | Order API-version | Product API-version |
|---|---|---|
| 2.0.0-alpha6 | 1.0 | 4.9.0 |
