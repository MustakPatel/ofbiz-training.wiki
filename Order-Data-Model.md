## sample in one JSON 
```JSON
{
  "orderId": "50220501439",
  "customerName": "Mustak Patel",
  "contactNo": "7999879035",
  "gender": "M",
  "email": "mustakpatel278@gmail.com",
  "orderDate": "2021/09/20",
  "orderTotal": "1200.0",
  "address": [
    {
      "name": "Hotwax Systems",
      "buildingNo": "80",
      "line1": "Scheme Number 78",
      "line2": "Part II, Vijay Nagar",
      "city": "Indore",
      "state": "Madhya Pradesh",
      "country": "India",
      "postalCode": "452010",
      "addressType": "Office"
    }
  ],
  "orderItems": [
    {
      "itemSeqId": "0001",
      "productId": "GZ-100",
      "itemTotal": "400"
    },
    {
      "itemSeqId": "0002",
      "productId": "GZ-101",
      "itemTotal": "400"
    },
    {
      "itemSeqId": "0003",
      "productId": "GZ-102",
      "itemTotal": "400"
    }
  ]
}
```

## Order Header
```JSON
[{
    "orderId":"WSCO1",
    "orderTypeId":"SALES_ORDER",
    "salesChannelEnumId":"WEB_SALES_CHANNEL",
    "orderDate":"2021-7-20 09:00:00",
    "priority":"0", 
    "entryDate":"2021-7-20 09:00:00",
    "statusId":"ORDER_APPROVED", 
    "currencyUom":"USD",
    "originFacilityId":"WebStoreWarehouse", 
    "productStoreId":"9000", 
    "grandTotal":"10000.00"
}]
```
## OrderItem
```JSON
[{
    "orderId":"WSCO1",
    "orderItemSeqId":"00001",
    "orderItemTypeId":"PRODUCT_ORDER_ITEM",
    "productId":"BASIC_TEE_BLUE_L",
    "prodCatelogId":"MSCatalog",
    "quantity":"5000.000",
    "selectedAmount":"00.000000",
    "unitPrice":"5000.000",
    "itemDescription":"Shirt",
    "statusId":"ITEM_CREATED",
},
{
    "orderId":"WSCO1",
    "orderItemSeqId":"00002",
    "orderItemTypeId":"PRODUCT_ORDER_ITEM", 
    "productId":"BASIC_TEE_RED_XL",
    "prodCatelogId":"MSCatalog",
    "quantity":"5000.000",
    "selectedAmount":"00.000000",
    "unitPrice":"5000.000", 
    "statusId":"ITEM_CREATED",
}]
```
## OrderItemShipGroup
```JSON
[{
    "orderId":"WSCO1",
    "shipGroupSeqId":"00002",
    "shipmentMethodTypeId":"STANDARD",
    "carrierRoleTypeId":"CARRIER",
    "facilityId":"WebStoreWarehouse",
    "contactMechId":"10041"
}]
```
## OrderItemShipGroupAssoc
```JSON
[{
    "orderId":"WSCO1",
    "orderItemSeqId":"00001",
    "shipGroupSeqId":"00002",
    "quantity":"5000.000"
},
{
    "orderId":"WSCO1",
    "orderItemSeqId":"00002",
    "shipGroupSeqId":"00002",
    "quantity":"5000.000"
}]
```
## OrderContactMech
```JSON
[{
    "orderId":"WSCO1",
    "contactMechPurposeTypeId":"SHIPPING_LOCATION",
    "contactMechId":"10041"
}
{
    "orderId":"WSCO1",
    "contactMechPurposeTypeId":"BILLING_LOCATION",
    "contactMechId":"10041"
}]
```
## OrderRole
```JSON
[{
    "orderId":"WSCO1",
    "partyId":"Company",
    "roleTypeId":"BILL_FROM_VENDOR"
},
{
    "orderId":"WSCO1",
    "partyId":"DEMO",
    "roleTypeId":"BILL_TO_CUSTOMER"
},
{
    "orderId":"WSCO1",
    "partyId":"DEMO",
    "roleTypeId":"SHIP_TO_CUSTOMER"
},
{
    "orderId":"WSCO1",
    "partyId":"DEMO",
    "roleTypeId":"END_USER_CUSTOMER"
},
{
    "orderId":"WSCO1",
    "partyId":"DEMO",
    "roleTypeId":"PLACING_CUSTOMER"
}]
```