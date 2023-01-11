**Description:**  Users Comment


<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|PRIMARY|comment_id |int(11)|NO|||Reference Id for each comment. |
||vehicle_id |int(11)|NO||[tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars)|Id of ads which got the the comment.|
||userid|int(11)|NO||[tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)|Id of the user who have commented on the ad.|
||commenttext|text|NO|||Comment Content.|
||datetime|datetime|NO|||Data and time when user commented.|
||isdeleted|tinyint(4)|NO|0||Status of the comment. If not deleted then it is 0. If deleted then 1.**Check if this is working**|
||parent_id|int(11)|NO|||??|


</details>
<details>
    <summary>Relations</summary> 

| Foreign table| Primary table| Joins| Description|
| -------------| -------------| -----| -----------|
|tbl_comments|[tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars)||tbl_comments_ibfk_2 Foreign key constraint referencing *carid*. |
|tbl_comments|[tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)||tbl_comments_ibfk_1 Foreign key constraint referencing *u_id*.|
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

* [tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars)
* [tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)

</details>
<details>
    <summary>Used By</summary> 
</details>
