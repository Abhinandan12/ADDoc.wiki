**Description:** We have a seperate web panel for admin where an admin can modify ads, users etc details. This table contains the credential information to get the access of admin panel.


<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|Primary| userid|int(11)|No|Null||Numeric ID used for reference to a Admin Users within the database.It is Auto Incremented|
||usertype|tinyint(4)|No|1||Type of Admin.We have defined two types of admin. "1" for Main Admin. "2" For Sub Admin.|
||username|varchar(255)|No|NULL||User Name Of admin|
||phone|varchar(50)|No|NULL||Phone Number Of admin|
||e-mail|varchar(150)|No|NULL||Email Address Of admin|
||profile_pic|varchar(255)|No|NULL||Profile Picture Of admin|
||password|varchar(1000)|No|NULL||Password of admin|
||show_passkey|varchar(255)|Yes|NULL||??|
||createddate|datetime|No|NULL||When an administrator is created.|
||access|varchar(255)|No|NULL||??|

</details>
<details>
    <summary>Relations</summary> 

| Foreign table| Primary table| Joins| Description|
| -------------| -------------| -----| -----------|
|||||
|||||
|||||
</details>
<details>
    <summary>Unique Keys</summary> 

| Key name| Columns| Description|
| --------| -------| -----------|
||userid|Primary key (auto incremented) constraint.|
|||
</details>
<details>
    <summary>Uses</summary> 
</details>
<details>
    <summary>Used By</summary> 
</details>
























































