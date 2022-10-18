Improving the order fulfillment process begins with having a strategy that is designed for your specific business needs. How many orders is your company shipping out each month? Careful tracking of how many orders you’ve been receiving in the past can help you better know how to manage future inventory needs.  
  
Are you featuring multiple products or just one or two? If there are dozens of products, you’ll want to consider a detailed inventory classification system to know about the management process. Improving the fulfillment process starts with analyzing your specific business from start to finish. There are, however, several general steps almost any company should know about so they can take to improve management of the processes in order fulfillment.  

Here we are gonna create an order with some items and see how we can manage all the details in an organized way.  

First of all, we are creating JSON data for our own understanding. and then we will perform some queries on these tables. 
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
    "statusId":"ITEM_APPROVED",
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
    "statusId":"ITEM_APPROVED",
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
    "contactMechId":"10042"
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
#SQL-Queries
### SQL for inserting data into orderHeader entity :
```SQL
INSERT INTO ORDER_HEADER(orderId,orderTypeId,salesChannelEnumId,orderDate,priority,entryDate,statusId,currencyUom,originFacilityId,productStoreId,grandTotal) VALUES ('WSCO1','SALES_ORDER','WEB_SALES_CHANNEL','2021-7-20 09:00:00',0,'2021-7-20 09:00:00','ORDER_APPROVED','USD','WebStoreWarehouse',9000,10000.00);
```
### SQL for inserting data into orderItem entity :
```SQL
INSERT INTO ORDER_ITEM(orderId,orderTypeId,salesChannelEnumId,orderDate,priority,entryDate,statusId,currencyUom,originFacilityId,productStoreId) VALUES ('WSCO1','00001','PRODUCT_ORDER_ITEM','BASIC_TEE_BLUE_L',MSCatalog,'5000.000','00.000000','5000.000','Shirt',ITEM_CREATED);
INSERT INTO ORDER_ITEM(orderId,orderTypeId,salesChannelEnumId,orderDate,priority,entryDate,statusId,currencyUom,originFacilityId,productStoreId) VALUES ('WSCO1','00002','PRODUCT_ORDER_ITEM','BASIC_TEE_RED_XL',MSCatalog,'5000.000','00.000000','5000.000',Shirt,ITEM_CREATED);
```
### SQL for inserting data into orderItemShipGroup entity : 
```SQL
INSERT INTO ORDER_ITEM_SHIP_GROUP(orderId,shipGroupSeqId,shipmentMethodTypeId,carrierRoleTypeId,facilityId,contactMechId) VALUES ('WSCO1',00002,'STANDARD','CARRIER','WebStoreWarehouse',10041);

```
### SQL for inserting data into orderItemShipGroupAssoc entity : 
```SQL
INSERT INTO ORDER_ITEM_SHIP_GROUP_ASSOC(orderId,orderItemSeqId,shipGroupSeqId,quantity) VALUES ('WSCO1',00001,00002,5000.000);
INSERT INTO ORDER_ITEM_SHIP_GROUP_ASSOC(orderId,orderItemSeqId,shipGroupSeqId,quantity) VALUES ('WSCO1',00002,00002,5000.000);
```
### SQL for inserting data into orderContactMech entity : 
```SQL
INSERT INTO ORDER_ITEM_SHIP_GROUP_ASSOC(orderId,orderItemSeqId,shipGroupSeqId,quantity) VALUES ('WSCO1',00001,00002,5000.000);
INSERT INTO ORDER_ITEM_SHIP_GROUP_ASSOC(orderId,orderItemSeqId,shipGroupSeqId,quantity) VALUES ('WSCO1',00002,00002,5000.000);
```
### SQL for inserting data into orderRole entity : 
```SQL
INSERT INTO ORDER_ROLE(orderId,partyId,roleTypeId) VALUES ('WSCO1','Company','BILL_FROM_VENDOR');
INSERT INTO ORDER_ROLE(orderId,partyId,roleTypeId) VALUES ('WSCO1','DEMO','BILL_TO_CUSTOMER');
INSERT INTO ORDER_ROLE(orderId,partyId,roleTypeId) VALUES ('WSCO1','DEMO','SHIP_TO_CUSTOMER');
INSERT INTO ORDER_ROLE(orderId,partyId,roleTypeId) VALUES ('WSCO1','DEMO','END_USER_CUSTOMER');
INSERT INTO ORDER_ROLE(orderId,partyId,roleTypeId) VALUES ('WSCO1','DEMO','PLACING_CUSTOMER');
```
