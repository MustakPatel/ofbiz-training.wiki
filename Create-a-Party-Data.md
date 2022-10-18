1) A person can be a party.

2) A Group of parties is also a party that is called a party group
## Types of party :
```JSON
[{
    "partyId": "10011", 
    "partyTypeId": "PERSON",
    "statusId" : "PARTY_ENABLED"
},
{   
    "partyId": "10012",
    "partyTypeId": "PARTY_GROUP",
    "statusId" : "PARTY_ENABLED"
},
{   
    "partyId": "10013",
    "partyTypeId": "AUTOMATED_AGENT",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10014",
    "partyTypeId": "CORPORATION",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10015",
    "partyTypeId": "FAMILY",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10016",
    "partyTypeId": "GOVERNMENT_AGENCY",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10017",
    "partyTypeId": "INFORMAL_GROUP",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10018",
    "partyTypeId": "LEGAL_ORGANIZATION",
    "statusId" : "PARTY_DISABLED"
},
{   
    "partyId": "10019",
    "partyTypeId": "TEAM",
    "statusId" : "PARTY_DISABLED"
}]
```
## Person : 
```JSON
[{
    "partyId": "10010",
    "Firstname": "Mustak",
    "LastName": "Patel",
    "nickname": "Faiz",
    "gender": "Male",
    "Birthdate": "25-01-1999"
}]
```
## PartyGroup : 
```JSON
[{
    "partyId": "10012",
    "groupName": "Sunrise"
}]
```
## PartyRole : 
```JSON
[{
    "partyId": "10011",
    "roleTypeId": "CUSTOMER"
},
{
    "partyId": "10012",
    "roleTypeId": "SUPPLIER" 
}]
```
## ContactMech : 
```JSON
[{
    "contactMechId": "10010",
    "contactMechTypeId": "POSTAL_ADDRESS"
},
{
    "contactMechId": "10001",
    "contactMechTypeId": "TELECOM_NUMBER"
},
{
    "contactMechId": "10002",
    "contactMechTypeId": "EMAIL_ADDRESS",
    "infoString": "palash@example.com"
},
{
    "contactMechId": "10003",
    "contactMechTypeId": "POSTAL_ADDRESS"
},
{
    "contactMechId": "10004",
    "contactMechTypeId": "TELECOM_NUMBER"
},
{
    "contactMechId": "10005",
    "contactMechTypeId": "EMAIL_ADDRESS",
    "infoString": "sunrise@example.com"
}]
```
## PartyContactMech : 
```JSON
[{
    "partyId": "10011",
    "contactMechId": "10000",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10011",
    "contactMechId": "10001",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10011",
    "contactMechId": "10002",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10012",
    "contactMechId": "10003",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10012",
    "contactMechId": "10004",
    "fromDate": "2018-03-23 12:34:04.747"
},
{
    "partyId": "10012",
    "contactMechId": "10005",
    "fromDate": "2018-03-23 12:34:04.747"
}]
```
## PartyContactMechPurpose : 
```JSON
[{
    "partyId": "10011",
    "contactMechId": "10000",
    "contactMechPurposeTypeId": "PRIMARY_LOCATION",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10011",
    "contactMechId": "10001",
    "contactMechPurposeTypeId": "PRIMARY_PHONE",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10011",
    "contactMechId": "10002",
    "contactMechPurposeTypeId": "PRIMARY_EMAIL",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10012",
    "contactMechId": "10003",
    "contactMechPurposeTypeId": "PRIMARY_LOCATION",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10012",
    "contactMechId": "10004",
    "contactMechPurposeTypeId": "PRIMARY_PHONE",
    "fromDate": "2018-04-25 12:42:36.304"
},
{
    "partyId": "10012",
    "contactMechId": "10005",
    "contactMechPurposeTypeId": "PRIMARY_EMAIL",
    "fromDate": "2018-04-25 12:42:36.304"
}]
[{
  "name": "Faiz Patel",
  "mobileNo": "7999879035",
  "gender": "M",
  "email": "mustakpatel278@gmail.com"
  "address":[{
	"streetAddress": " 72 Bhopal road",
	"area": "Khatamba Marg",
	"city": "Dewas",
	"state": "Madhya Pradesh",
	"country": "India",
	"postalCode":"455001",
	}]
}]
```
# SQL-QUERIES

### SQL for the party with person type: 
```SQL
INSERT INTO PARTY (PARTY_ID, PARTY_TYPE_ID, STATUS_ID) VALUES ('P10011', 'PERSON', 'PARTY_ENABLED')
```
### SQL to insert values into person entity :
```SQL
INSERT INTO PERSON (PARTY_ID, FIRST_NAME, LAST_NAME, GENDER, OCCUPATION) VALUES ('P10011', 'Mustak', 'Patel', 'M', 'Software Engineer')
```
### SQL to insert e-mail into Contact Mech, Party Contact Mech and Party Contact Mech Purpose entites :
```SQL
INSERT INTO CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID, INFO_STRING) VALUES ('10002', 'EMAIL_ADDRESS', 'mustakpatel278@gmail.com')

INSERT INTO PARTY_CONTACT_MECH_PURPOSE (PARTY_ID, CONTACT_MECH_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES ('P10011', '10002', 'PRIMARY_EMAIL', '2022-04-01 08:17:41.000')

INSERT INTO PARTY_CONTACT_MECH (PARTY_ID, CONTACT_MECH_ID, FROM_DATE) VALUES ('P10011', '10002', '2022-04-01 08:17:41.000')
```
### SQL to insert Phone Number into Contact Mech and Telecom Number entities : 
```SQL
INSERT INTO CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID) VALUES ('10001', 'TELECOM_NUMBER')

INSERT INTO TELECOM_NUMBER (CONTACT_MECH_ID, COUNTRY_CODE, CONTACT_NUMBER) VALUES ('10001', '+91', '9111460152')

INSERT INTO PARTY_CONTACT_MECH_PURPOSE (PARTY_ID, CONTACT_MECH_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES ('P10011', '10001', 'PHONE_MOBILE', '2022-04-01 08:17:41.000')

INSERT INTO PARTY_CONTACT_MECH (PARTY_ID, CONTACT_MECH_ID, FROM_DATE) VALUES ('P10011', '10001', '2022-04-01 08:17:41.000')
```
### SQL to insert details in Contact Mech, Postal Address, Party Contact Mech Purpose, and Party Contact Mech entities for SHIPPING_LOCATION: 
```SQL
INSERT INTO CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID) VALUES ('10012', 'POSTAL_ADDRESS')

INSERT INTO POSTAL_ADDRESS (CONTACT_MECH_ID, TO_NAME, ADDRESS1, ADDRESS2, CITY, POSTAL_CODE, COUNTRY_GEO_ID, STATE_PROVINCE_GEO_ID) VALUES ('10012', 'Mustak Patel (Faiz)', 'Khatamba Bhopal ROAD', 'Village Pitawla POST Rajoda', 'Dewas', '455001', 'IND', 'MP')

INSERT INTO PARTY_CONTACT_MECH (PARTY_ID, CONTACT_MECH_ID, FROM_DATE) VALUES ('P10011', '10012', '2022-04-01 08:17:41.000')

INSERT INTO PARTY_CONTACT_MECH_PURPOSE (PARTY_ID, CONTACT_MECH_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES ('P10011', '10012', 'SHIPPING_LOCATION', '2022-04-01 08:17:41.000')
```
### SQL to insert details in Contact Mech, Postal Address, Party Contact Mech Purpose, and Party Contact Mech entities for BILLING_LOCATION: 
```SQL
INSERT INTO CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID) VALUES ('10014', 'POSTAL_ADDRESS')

INSERT INTO POSTAL_ADDRESS (CONTACT_MECH_ID, TO_NAME, ADDRESS1, ADDRESS2, CITY, POSTAL_CODE, COUNTRY_GEO_ID, STATE_PROVINCE_GEO_ID) VALUES ('10014', 'Mustak Patel (Faiz)', 'Khatamba Bhopal ROAD', 'Village Pitawla POST Rajoda', 'Dewas', '455001', 'IND', 'MP')

INSERT INTO PARTY_CONTACT_MECH (PARTY_ID, CONTACT_MECH_ID, FROM_DATE) VALUES ('P10011', '10014', '2022-04-01 08:17:41.000')

INSERT INTO PARTY_CONTACT_MECH_PURPOSE (PARTY_ID, CONTACT_MECH_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES ('P10011', '10014', 'BILLING_LOCATION', '2022-04-01 08:17:41.000')

```

### SQL to insert Address into Contact Mech, Postal Address entities, Party Contact Mech Purpose, and Party Contact Mech entities: 
```SQL
INSERT INTO CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID) VALUES ("10010", "POSTAL_ADDRESS")

INSERT INTO CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID) VALUES ("10003", "POSTAL_ADDRESS")

INSERT INTO POSTAL_ADDRESS (CONTACT_MECH_ID, TO_NAME, ADDRESS1, ADDRESS2, CITY, POSTAL_CODE, COUNTRY_GEO_ID, STATE_PROVINCE_GEO_ID) VALUES ("10010", "Mustak Patel (Faiz)", "Khatamba Bhopal ROAD", "Village Pitawla POST Rajoda", "Dewas", "455001", "IND", "MP")

INSERT INTO POSTAL_ADDRESS (CONTACT_MECH_ID, TO_NAME, ADDRESS1, ADDRESS2, CITY, POSTAL_CODE, COUNTRY_GEO_ID, STATE_PROVINCE_GEO_ID) VALUES ("10003", "HOTWAX SYSTEMS", "80 SCHEME NUMBER 78", "PART II, VIJAY NAGARR", "INDORE", "452010", "IND", "MP")

INSERT INTO PARTY_CONTACT_MECH (PARTY_ID, CONTACT_MECH_ID, FROM_DATE) VALUES ("10011", "10002", "2022-04-01 08:17:41.000")

INSERT INTO PARTY_CONTACT_MECH (PARTY_ID, CONTACT_MECH_ID, FROM_DATE) VALUES ("10011", "10001", "2022-04-01 08:17:41.000")

INSERT INTO PARTY_CONTACT_MECH (PARTY_ID, CONTACT_MECH_ID, FROM_DATE) VALUES ("10011", "10010", "2022-04-01 08:17:41.000")

INSERT INTO PARTY_CONTACT_MECH (PARTY_ID, CONTACT_MECH_ID, FROM_DATE) VALUES ("10011", "10003", "2022-04-01 08:17:41.000")

INSERT INTO PARTY_CONTACT_MECH_PURPOSE (PARTY_ID, CONTACT_MECH_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES ("10011, "10002", "PRIMARY_EMAIL", "2022-04-01 08:17:41.000")

INSERT INTO PARTY_CONTACT_MECH_PURPOSE (PARTY_ID, CONTACT_MECH_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES ("10011", "10001", "PHONE_MOBILE", "2022-04-01 08:17:41.000")

INSERT INTO PARTY_CONTACT_MECH_PURPOSE (PARTY_ID, CONTACT_MECH_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES ("10011", "10010", "SHIPPING_LOCATION", "2022-04-01 08:17:41.000")

INSERT INTO PARTY_CONTACT_MECH_PURPOSE (PARTY_ID, CONTACT_MECH_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES ("10011", "10003", "ALT_SHIP_LOCATION", "2022-04-01 08:17:41.000")
```
### Hotwax Systems : 
```SQL
INSERT INTO PARTY (PARTY_ID, PARTY_TYPE_ID, STATUS_ID) VALUES ("01786", "PARTY_GROUP", "PARTY_ENABLED")

INSERT INTO PARTY_CONTACT_MECH (PARTY_ID, CONTACT_MECH_ID, FROM_DATE) VALUES ("01786", "1004", "2022-04-01 08:17:41.000")

INSERT INTO PARTY_CONTACT_MECH_PURPOSE (PARTY_ID, CONTACT_MECH_ID, CONTACT_MECH_PURPOSE_TYPE_ID, FROM_DATE) VALUES ("01786", "1004", "GENERAL_LOCATION", "2022-04-01 08:17:41.000")
```
### by using ofbiz framework
Create SystemProperty data to download the directory (We will fetch JSON file from this location)  
```XML
        <SystemProperty systemResourceId="TEMP_CONFIG" systemPropertyId="json.download.dir"  systemPropertyValue="runtime/ftp/json/download/"/>

```  
## Create a service to process JSON files : 
### Service Definition :
```XML  
    <service name="processJsonFiles" engine="java"
             location="co.hotwax.training.JSONServices" invoke="processJsonFiles" auth="true" semaphore="wait">
        <description>Process Json Files</description>
    </service>  
```  
### Service Implementation : 
```JAVA  
    public static Map<String, Object> processJsonFiles(DispatchContext dctx, Map<String, Object> context) {
        Delegator delegator = dctx.getDelegator();
        LocalDispatcher dispatcher = dctx.getDispatcher();
        GenericValue userLogin = (GenericValue) context.get("userLogin");

        try {
            Properties configs = EntityUtilProperties.getProperties(delegator, TEMP_CONFIG);
            String downloadDir =  configs.getProperty("json.download.dir");
            File directory = new File(downloadDir);
            if(!directory.exists()) {
                directory.mkdirs();
            }

            File[] fileList = directory.listFiles();
            for (File file : fileList) {
                byte[] messageIn = StreamUtils.readStream(new FileInputStream(file.getAbsolutePath()));
                String fileContent = new String(messageIn);

                Map<String, Object> createPartyDataCtx = new HashMap<>();
                createPartyDataCtx.put("jsonData", fileContent);
                createPartyDataCtx.put("userLogin", userLogin);
                Map<String, Object> createPartyDataResult = dispatcher.runSync("createPartyData", createPartyDataCtx, 300, true);
                if (ServiceUtil.isError(createPartyDataResult)) {
                    Debug.logError("Problem occurred while executing service createPartyData " + ServiceUtil.getErrorMessage(createPartyDataResult), MODULE);
                }

                Map<String, Object> createOrderDataCtx = new HashMap<>();
                createOrderDataCtx.put("jsonData", fileContent);
                createOrderDataCtx.put("userLogin", userLogin);
                Map<String, Object> createOrderDataResult = dispatcher.runSync("createOrderData", createOrderDataCtx, 300, true);
                if (ServiceUtil.isError(createOrderDataResult)) {
                    Debug.logError("Problem occurred while executing service createOrderData " + ServiceUtil.getErrorMessage(createOrderDataResult), MODULE);
                }

            }

        } catch (GenericServiceException | IOException e) {
            Debug.logError(e, "Problem occurred when reading files.", MODULE);
            return ServiceUtil.returnError(e.getMessage());
        }
        return ServiceUtil.returnSuccess();
    }

```    
## Create a service to create a customer : 
### Service Definition :
```XML  
    <service name="createPartyData" engine="java"
             location="location="co.hotwax.training.JSONServices" invoke="createPartyData" auth="true">
        <description>Create a Party from Json Data</description>
        <attribute name="jsonData" mode="IN" type="String" optional="false" />
        <attribute name="partyId" mode="OUT" type="String" optional="false" />
    </service>
```  
### Service Implementation : 
```JAVA  
    public static Map<String, Object> createPartyData(DispatchContext ctx, Map<String, ? extends Object> context) {
               Delegator delegator = ctx.getDelegator();
        LocalDispatcher dispatcher = ctx.getDispatcher();
        GenericValue userLogin = (GenericValue) context.get("userLogin");
        String jsonData = (String) context.get("jsonData");

        Debug.logInfo("Started processing Sisu jsonData: " + jsonData, MODULE);

        Map<String, Object> result = ServiceUtil.returnSuccess();

        try {
            JSON jsonObject = JSON.from(jsonData);
            Converter<JSON, Map> converter = Converters.getConverter(JSON.class, Map.class);
            Map<String, Object> createPartyMap = converter.convert(jsonObject);
            Map<String, Object> summaryResult = dispatcher.runSync("createPerson", UtilMisc.<String, Object>toMap("description",
                    createPartyMap.get("description"), "firstName", createPartyMap.get("firstName"), "lastName", createPartyMap.get("lastName"), "userLogin", userLogin, "comments",
                    createPartyMap.get("comments")));

            if (ServiceUtil.isError(summaryResult)) {
                Debug.logError(ServiceUtil.getErrorMessage(summaryResult) + " - " + summaryResult, MODULE);
                return ServiceUtil.returnError("Problem occurred while calling createPerson service");
            }
            String partyId = (String) summaryResult.get("partyId");
            Map<String, Object> partyRole = UtilMisc.toMap("partyId", partyId, "roleTypeId", "CUSTOMER",
                    "userLogin", userLogin);
            dispatcher.runSync("createPartyRole", partyRole);

            if (ServiceUtil.isError(partyRole)) {
                return ServiceUtil.returnError(ServiceUtil.getErrorMessage(partyRole));
            }

                Map<String, Object> postalAdd = new HashMap<>();
                postalAdd.put("toName", firstName);
                postalAdd.put("address1", address1);
                postalAdd.put("address2", address2);
                postalAdd.put("city", city);
                postalAdd.put("countryGeoId", country);
                postalAdd.put("postalCode", postalCode);
                postalAdd.put("userLogin", userLogin);
                postalAdd.put("fromDate", UtilDateTime.nowTimestamp());

                Map<String, Object> partyPostalAddressResult = dispatcher.runSync("createPartyPostalAddress", postalAdd);
                String postalContactId = (String) partyPostalAddressResult.get("contactMechId");

                postalAdd.clear();
                postalAdd.put("userLogin", userLogin);
                postalAdd.put("contactMechId", postalContactId);
                postalAdd.put("partyId", partyId);
                postalAdd.put("contactMechPurposeTypeId", "PRIMARY_LOCATION");
                Map<String, Object> partyContactMechPurpose = dispatcher.runSync("createPartyContactMechPurpose", postalAdd);

            } catch (GenericServiceException e) {
                e.printStackTrace();
            }
        }
        return ServiceUtil.returnSuccess();
    }   
``` 

