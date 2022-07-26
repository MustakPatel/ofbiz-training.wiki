```JSON

{
  "employees": {
    "employee": [
      {
        "partyID": "01786",
        "partyType": "PERSON",
        "partystatus": "PARTY_ENABLED",
        "role": "Employee"
      },
      {
        "Title": "Mr",
        "Firstname": "Mustak",
        "LastName": "Patel",
        "nickname": "Faiz",
        "gender": "Male",
        "Birthdate": "25-01-1999"
      },
      {
        "Email_Address": "mutakpatel278@gmail.com",
        "Purposes": "PRIMARY E-MAIL ADDRESS"
      },
      {
        "POSTAL_ADDRESS": "vikash nagar 23D",
        "To Name": "Mustak",
        "Address Line": "Dewas",
        "City": "Dewas",
        "State": "MP",
        "Postal Code": "455001",
        "Country": "india"
      },
      {
        "PHONE_MOBILE": "9111460152",
        "Purposes": "main phone number"
      },
      {
        "PHONE_HOME": "7999879035",
        "Contact Purpose": "Main phone number"
      },
      {
        "GERNRAL_LOCATION": "Village pitawla Dist. Dewas MP"
      },
      {
        "User Login Id": "mustakpatel",
        "Password": "fz1M7Pdk"
      }
    ]
  }
}
```
# SQL-QUERIES

### First of all we insert the record into the master entity query to get the partyId
```SQL
insert into party (party_id,party_type_id,status_id,role_type_id) values ('01786','PERSON','PARTY_ENABLED','Empolyee'); 
```
### Secondly we create the person using the partyId
```sql
(party_id,first_name,middle_name,last_name,personal_title,gender,birth_date,height,weight) values ('01786','Mustak','Patel','Faiz','Mr.','Male','1999-01-25');
```