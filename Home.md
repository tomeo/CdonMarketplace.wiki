# CDONMarketplace: A .NET library for CDON Marketplace
![Nuget version](https://img.shields.io/nuget/vpre/CdonMarketplace)
![Nuget downloads](https://img.shields.io/nuget/dt/CdonMarketplace)

CDONMarketplace is a .NET library that enables you to authenticate and make API calls to CDON Marketplace. It's great for building custom CDON Marketplace Apps using C# and .NET. You can quickly and easily get up and running with CDON Marketplace using this library.

# Installation

CDONMarketplace is available on NuGet. Use the package manager console in Visual Studio to install it:
```
Install-Package CdonMarketplace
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

This Nuget package will do it's best to make sure its updated to use the latest contracts/schemas from https://schemas.cdon.com/product/.

The CDONMarketplace Nuget package versions follow [Semantic Versioning](https://semver.org/).

| CDONMarketplace Nuget Package version | Order API-version | Product API-version |
|---|---|---|
| 3.2.0                                 | 1.0               | 4.12.0              |
| 3.1.1                                 | 1.0               | 4.11.1              |
| 3.1.0                                 | 1.0               | 4.11.0              |
| 3.0.0                                 | 1.0               | 4.11.0              |
| 2.0.0                                 | 1.0               | 4.9.0               |
