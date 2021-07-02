To interact with the Order API you will need the API base URL and your API-key.

You will find your API-Key at the bottom of the [Connect Help Page](https://connect.marketplace.cdon.com/help). It is the same API-key that is used for the Product API.

The base URL should be set to https://admin.marketplace.cdon.com.

# OrderApiClient

Setup depedency injection of IOrderApiClient:

In Startup.cs:
```cs
services.AddSingleton<IOrderApiClient>(
    new OrderApiClient(
        Environment.GetEnvironmentVariable("CDON_ORDER_BASEURI"),
        Environment.GetEnvironmentVariable("CDON_APIKEY")));
```