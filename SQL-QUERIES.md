### First of all we insert the record into the master entity query to get the partyId
```SQL
insert into party (party_id,party_type_id,status_id,role_type_id) values ('01786','PERSON','PARTY_ENABLED','Empolyee'); 
```
### Secondly we create the person using the partyId
```sql
(party_id,first_name,middle_name,last_name,personal_title,gender,birth_date,height,weight) values ('01786','Mustak','Patel','Faiz','Mr.','Male','1999-01-25');
```