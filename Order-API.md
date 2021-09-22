To interact with the Order API you will need the API base URL and your API-key.

You will find your API-Key at the bottom of the [Connect Help Page](https://connect.marketplace.cdon.com/help). It is the same API-key that is used for the Product API.

The base URL should be set to https://admin.marketplace.cdon.com, which is not the same URL that is used for the Product API.

# OrderApiClient

Setup dependency injection of IOrderApiClient:

In Startup.cs:
```cs
services.AddSingleton<IOrderApiClient>(
    new OrderApiClient(
        "<CDON_ORDER_BASEURI>",
        "<YOUR_CDON_APIKEY>"));
```

## Using IOrderApiClient
```cs
public class CdonHandler
{
    private readonly IOrderApiClient _client;

    public async Task HandlePendingOrders()
    {
        var pendingOrders = await _client.GetAllPendingOrders();
        // Handle the orders
    }
}
```

## Methods

### GetPendingOrders
Fetches pending orders, maximum of 200 per request. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/get/order)

```
var pendingOrders = await _client.GetPendingOrders();
```

### GetAllPendingOrders
Fetches orders from `GetPendingOrders`, in batches of 200, until there are not more orders to fetch.

```
var pendingOrders = await _client.GetAllPendingOrders();
```

### GetOrder
Fetches a specific order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/get/order/%7BorderId%7D)

```
var pendingOrders = await _client.GetOrder(12345678);
```

### FulfillOrderRows
Will mark the supplied rows as delivered and returns the altered order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/post/orderdelivery)

```
var fulfillment = new OrderFulfillment
{
  OrderId = 12345678,
  Products = new [] {
    new OrderFulfillmentRow
    {
       OrderRowId = 1,
       QuantityToDeliver = 1,
       PackageId = "YOUR_TRACKING_ID",
       PackageCarrierId = // Get all package carriers using GetPackageCarriers
    }
  }
};
var order = await _client.FulfillOrderRows(fulfillment);
```

### ReturnOrderRows
Returns one or several items on an order and returns the altered order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/post/orderreturn)

```
var orderReturn = new OrderReturn
{
  OrderId = 12345678,
  Products = new [] {
    new OrderReturnRow
    {
       OrderRowId = 1,
       QuantityToReturn = 1,
    }
  }
};
var order = await _client.ReturnOrderRows(orderReturn );
```

### CancelOrderRows
Cancels one or several rows on an order and returns the altered order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/post/ordercancel)

```
var orderCancel = new OrderCancel
{
  OrderId = 12345678,
  Rows = new [] {
    new OrderCancelRow
    {
       OrderRowId = 1,
       QuantityToCancel = 1,
    }
  }
};
var order = await _client.CancelOrderRows(orderCancel);
```

### WritedownOrderRows
Performs a writedown one or several rows of an order and returns the altered order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/post/orderwritedown)

```
var orderWritedown = new OrderWritedown
{
  OrderId = 12345678,
  Rows = new [] {
    new OrderWritedownRow
    {
       OrderRowId = 1,
       QuantityToWriteDown = 1,
       WriteDownAmountPerItem = 3,
    }
  }
};
var order = await _client.WritedownOrderRows(orderWritedown);
```

### PackageOrderRows
Updates package carrier information one or several rows of an order and returns the altered order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/post/orderpackage)

```
var orderPackage = new OrderPackage
{
  OrderId = 12345678,
  Rows = new [] {
    new OrderPackageRow
    {
       OrderRowId = 1,
       PackageId = "YOUR_TRACKING_ID",
       PackageCarrierId = // Get all package carriers using GetPackageCarriers
    }
  }
};
var order = await _client.PackageOrderRows(orderPackage);
```

### PickOrderRows
Marks one or several rows of an order as picked and returns the altered order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/post/orderpicking)

```
var orderPicking = new OrderPicking
{
  OrderId = 12345678,
  Rows = new [] {
    new OrderPickingRow
    {
       OrderRowId = 1,
       QuantityToPick = 1,
    }
  }
};
var order = await _client.PickOrderRows(orderPicking);
```

### ShipOrderRows
Assigns an estimated date for when the order will be shipped from your warehouse and returns the altered order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/post/ordershipping)

```
var orderShipping = new OrderShipping
{
  OrderId = 12345678,
  Products = new [] {
    new OrderShippingRow
    {
       OrderRowId = 1,
       QuantityToShip = 1,
       ShippingDate = // DateTime instance containing date and time of estimated shipping time
    }
  }
};
var order = await _client.ShipOrderRows(orderShipping);
```

### ChargeNpuFee
Marks one or several order rows to charge NPU fee for and returns the altered order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/post/npu/chargenpufee)

```
var npuFee = new OrderNpuFee
{
  OrderId = 12345678,
  Products = new [] {
    new OrderNpuFeeRow
    {
       OrderRowId = 1,
       NpuQuantity = 1,
    }
  }
};
var order = await _client.ChargeNpuFee(npuFee);
```

### RetractNpuFee
Retracts a previously issued NPU fee and returns the altered order. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/post/npu/retractnpufee/{orderId})

```
var order = await _client.RetractNpuFee(12345678);
```

### GetPackageCarriers
Gets an updated list of available package carriers and their id. [Official documentation](https://connect.marketplace.cdon.com/help/api#orders/get/packagecarrier)

```
var packageCarriers  = await _client.GetPackageCarriers();
```

### GetOrderReturnAddresses
Get a list of all available returnaddresses to use when creating delivery notes [Official documentation](https://connect.marketplace.cdon.com/help/api#delivery%20note/get/returnaddress)

```
var returnAddresses = await _client.GetOrderReturnAddresses();
```

### GetDeliveryNote
Generate a delivery note as a PDF. [Official documentation](https://connect.marketplace.cdon.com/help/api#delivery%20note/post/deliverynote)

```
var orderDeliveryNote = new OrderDeliveryNote
{
  OrderId = 12345678,
  DeliveryNoteRows = new []
  {
    new OrderDeliveryNoteRow {
      ProductId = "your_sku",
      ProductName = "name_of_product",
      Quantity = 1,
    }
  },
  AddressId = // An addressId from GetOrderReturnAddresses
};
var deliveryNote = await _client.GetDeliveryNote();
```