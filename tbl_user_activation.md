**Description:** It contains the activation token during the registration process.


<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|Primary|id |int(11) |No|||Numeric Id referencing each generated token.|
||userid |int(11)|No|||User id of user who have generated the token.|
||activation_link |varchar(500)|No|||Random code is getting generated at the time of account creation.|
||created_at |datetime|No|CURRENT_TIMESTAMP||Time at which an account has been created. We need this information so that we can expire the generated code after fixed time.|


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
|||
</details>
<details>
    <summary>Uses</summary> 
</details>
<details>
    <summary>Used By</summary> 
</details>
