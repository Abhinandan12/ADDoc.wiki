**Description:**  Contains favourite ads of each users with date and time.


<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|Primary|favorites_id |int(11)|No|||Numeric Id Reference for each favourite ads marked by users.|
||user_id |int(11)|No||[tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)|User Id of user who has marked ad as favourite.|
||vehicle_id |int(11)|No||[tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars)|Ad Id which is favourite marked by the users.|
||datetime |datetime|No|||Date and time ads when ad got marked as favourite |


</details>
<details>
    <summary>Relations</summary> 

| Foreign table| Primary table| Joins| Description|
| -------------| -------------| -----| -----------|
|tbl_favorites|[tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars)||tbl_favorites_vehicle Foreign key constraint referencing *carid*.|
|tbl_favorites|[tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)|| tbl_favorites_ibfk_1 Foreign key constraint referencing *u_id*. |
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
