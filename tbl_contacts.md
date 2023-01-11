**Description:** Contains all details submitted through contact form.

<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|Primary|contact_id |int(11)|NO|||Numeric Id used for reference who is submitting details through contact form .|
||contactname |varchar(255)|NO|||Name of the person who is submitting the form.|
||contactemail |varchar(255)|NO|||Email of the person who is submitting the form.|
||contactno |varchar(255)|YES|null||Contact number of the person who is submitting the form.|
||contactsubject |varchar(255)|NO|||Subject of the form.|
||contactdetails |text|NO|||Content of the subject.|
||datetime|datetime|NO|||When form gets submitted.|
||isdeleted|tinyint(4)|NO|0||??|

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
