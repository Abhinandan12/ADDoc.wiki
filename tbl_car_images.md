**Description:** Contains File name of ads image posted by users on website.


<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|PRIMARY|id |int(11)|NO|||Reference for each image.|
||car_id |int(11)|NO|||ID of ads referencing to *carid* of table [tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars).|
||file_name|char(80)|NO|||File name of image.|
||order_id|tinyint(4)|NO|1||??|


</details>
<details>
    <summary>Relations</summary> 

| Foreign table| Primary table| Joins| Description|
| -------------| -------------| -----| -----------|
|tbl_car_images|[tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars)||foriegnkey_tbl_car_images Foreign key constraint referencing *carid*. |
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

* [tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars)
</details>
<details>
    <summary>Used By</summary> 
</details>
