**Description:** Registered users information.


<details>
    <summary>Columns details</summary> 

| Key     | ColumnName            | Data type    | Null | Default | References | Description |
| ------- | --------------------- | ------------ | ---- | ------- | ---------- | ----------- |
| Primary | u_id                  | int(11)      | NO   | NULL    |            | Numeric id referencing each registered users.|
|         | usertype              | tinyint(4)   | NO   | 0       |            |1=users 2=private dealer 3=agency dealer 4=admin 5=super user|
|         | logintype             | varchar(25)  | YES  | NULL    |            |?? |
|         | gmailid               | varchar(255) | NO   | NULL    |            |??|
|         | facebookid            | varchar(255) | NO   | NULL    |            | ??|
|         | firstname             | varchar(255) | YES  | NULL    |            | First name of user. |
|         | lastname              | varchar(255) | YES  | NULL    |            | Last name of user. |
|         | username              | varchar(255) | NO   | NULL    |            | User name. |
|         | email                 | varchar(255) | NO   | NULL    |            | Email id of User.|
|         | password              | text         | NO   | NULL    |            | Hashed password.|
|         | profilepic            | varchar(255) | YES  | NULL    |            | Profile pic name of user. |
|         | is_active             | tinyint(4)   | NO   | 0       |            | ??|
|         | is_deleted            | tinyint(4)   | NO   | 0       |            | ??|
|         | createaccountdatetime | datetime     | NO   | NULL    |            | Time and date,When user have registred.|
|         | contactno             | varchar(25)  | YES  | NULL    |            |Contact number of user.|
|         | company               | varchar(255) | YES  | NULL    |            |Company name of user.|
|         | websites              | varchar(255) | YES  | NULL    |            |Website name of user. |
|         | details               | text         | YES  | NULL    |            |??|
|         | nocall                | int(11)      | NO   | NULL    |            |??|
|         | noemail               | int(11)      | NO   | NULL    |            |??|
|         | noaddress             | int(11)      | NO   | NULL    |            |??|
|         | active                | varchar(10)  | NO   | NULL    |            |??|
|         | street                | text         | NO   | NULL    |            |Street name of user.|
|         | st_no                 | text         | NO   | NULL    |            |Street number of user.|
|         | zip                   | text         | NO   | NULL    |            |Zip code of user.|
|         | city                  | text         | NO   | NULL    |            |City of user.|
|         | is_super              | int(11)      | NO   | 0       |            |??|

</details>
<details>
    <summary>Relations</summary> 

| Foreign table| Primary table| Joins| Description|
| -------------| -------------| -----| -----------|
|[tbl_comments](https://github.com/Abhinandan12/Test/wiki/tbl_comments)|tbl_users||tbl_comments_ibfk_1 Foreign key constraint referencing *u_id*.|
|[tbl_favorites](https://github.com/Abhinandan12/Test/wiki/tbl_favorites)|tbl_users|| tbl_favorites_ibfk_1 Foreign key constraint referencing *u_id*. |
|[tbl_messages](https://github.com/Abhinandan12/Test/wiki/tbl_messages)|tbl_users||tbl_messages_ibfk_2 Foreign key constraint referencing *u_id*.|
|tbl_messages|tbl_users||tbl_messages_ibfk_3 Foreign key constraint referencing *u_id*.|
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

* [tbl_comments](https://github.com/Abhinandan12/Test/wiki/tbl_comments) 
* [tbl_favorites](https://github.com/Abhinandan12/Test/wiki/tbl_favorites)
* [tbl_messages](https://github.com/Abhinandan12/Test/wiki/tbl_messages)

</details>
