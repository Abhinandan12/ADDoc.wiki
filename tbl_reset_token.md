**Description:** Contains generated code when users request for forget password.


<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|Primary|id |int(11)|No|||Numeric ID referencing each generated id.|
||userId |int(11)|No|||User id of user who has generated the reset token for forgot password.|
||reset_token |varchar(500)|No|||Generated token.This generated token will be emailed to user to verify his identity.  |
||generation_time |datetime|No|CURRENT_TIMESTAMP||Generated token time. We are capturing this time so that we can compare token generation time and make the token invalid after fixed time.|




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
