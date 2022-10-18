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
[
    {
        "order_Id": "WSCO1",
        "order_Type_Id": "SALES_ORDER",
        "order_Date": "2021-7-20 09:00:00",
        "priority": "2",
        "entry_Date": "2021-7-20 09:00:00",
        "status_Id": "ORDER_APPROVED",
        "currency_Uom": "USD",
        "origin_Facility_Id": "WebStoreWarehouse",
        "product_Store_Id": "9000",
        "grand_Total": "60.0"
    }
]
```
## OrderItem
```JSON
[
    {
        "order_Id": "WSCO1",
        "order_Item_Type_Id": "PRODUCT_ORDER_ITEM",
        "order_Item_Seq_Id": "00001",
        "product_Id": "GZ-2644",
        "quantity": "2.00",
        "unit_Price": "48.0",
        "item_Description": "Round Gizmo",
        "status_Id": "ITEM_APPROVED"
    },
    {
        "order_Id": "WSCO1",
        "order_Item_Type_Id": "PRODUCT_ORDER_ITEM",
        "order_Item_Seq_Id": "00002",
        "product_Id": "WG-1111",
        "quantity": "2.00",
        "unit_Price": "12.0",
        "item_Description": "Micro Chrome Widget",
        "status_Id": "ITEM_APPROVED"
    }
]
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
INSERT INTO ORDER_HEADER(order_Id,order_Type_Id,order_Date,priority,entry_Date,status_Id,currency_Uom,origin_Facility_Id,product_Store_Id,grand_Total) VALUES ('WSCO1','SALES_ORDER','2021-7-20 09:00:00','2','2021-7-20 09:00:00','ORDER_APPROVED','USD','WebStoreWarehouse','9000',60.0)
```
### SQL for inserting data into orderItem entity :
```SQL
INSERT INTO ORDER_ITEM(order_Id,order_Item_Type_Id,order_Item_Seq_Id,product_Id,quantity,unit_Price,item_Description,status_Id) VALUES ('WSCO1','PRODUCT_ORDER_ITEM','00001','GZ-2644',2.00,48.0,'Round Gizmo','ITEM_APPROVED')
INSERT INTO ORDER_ITEM(order_Id,order_Item_Type_Id,order_Item_Seq_Id,product_Id,quantity,unit_Price,item_Description,status_Id) VALUES ('WSCO1','PRODUCT_ORDER_ITEM','00002','WG-1111',2.00,12.0,'Micro Chrome Widget','ITEM_APPROVED')
```
### SQL for inserting data into orderItemShipGroup entity : 
```SQL
INSERT INTO ORDER_ITEM_SHIP_GROUP(order_Id,ship_Group_Seq_Id,shipment_Method_Type_Id,carrier_Role_Type_Id,facility_Id,contact_Mech_Id) VALUES ('WSCO1',00002,'STANDARD','CARRIER','WebStoreWarehouse',10041);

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
