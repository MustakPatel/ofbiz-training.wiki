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
INSERT INTO PARTY (PARTY_ID, PARTY_TYPE_ID, STATUS_ID) VALUES ("10011", "PERSON", "PARTY_ENABLED")
```
### SQL to insert values into person entity :
```SQL
INSERT INTO PERSON (PARTY_ID, FIRST_NAME, LAST_NAME, GENDER, OCCUPATION) VALUES ("10011", "Mustak", "Patel", "M", "Software Engineer")
```
### SQL to insert e-mail into Contact Mech entity :
```SQL
INSERT INTO CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID, INFO_STRING) VALUES ("10002", "EMAIL_ADDRESS", "mustakpatel278@gmail.com")
```
### SQL to insert Phone Number into Contact Mech and Telecom Number entities : 
```SQL
INSERT INTO CONTACT_MECH (CONTACT_MECH_ID, CONTACT_MECH_TYPE_ID) VALUES ("10001", "TELECOM_NUMBER")

INSERT INTO TELECOM_NUMBER (CONTACT_MECH_ID, COUNTRY_CODE, CONTACT_NUMBER) VALUES ("10001", "+91", "9111460152")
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