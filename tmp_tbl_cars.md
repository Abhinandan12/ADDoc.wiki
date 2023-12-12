**Description:**  All ads from xtool database are getting migrated into this table.We have [triggers](https://github.com/Abhinandan12/Test/wiki/Triggers) for delete,update and insert that sense the insertion, deletion and updation of cars in the tbl_tmp_cars table and updates the total_count in the [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts) table.


<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|PRIMARY |carid|int(11)|No|||Each ad is assigned with a unique number.|
| |userid|int(11)|No|||We have two kinds of ads.One which registered users of au2mobile are posting. For this case *userid* in this table is same as *u_id* of table [tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users) . Second kind of ads which we have from other networks in this case we have fixed *userid* that is **194** .|
| |cartitleurl|text|No|||Title of ads.|
| |cartitlename|text|No|||
| |sellerttype|int(11)|No||||
|INDEX |carmake|varchar(255)|No|||Brand of the ads.|
|INDEX |carmodel|varchar(255)|No|||Model number of the Brand.|
|INDEX |kilometers|int(11)|No|||traveled distance by vehicle.|
|INDEX  |price|int(255)|No|||Price of the ad.|
| |registrationmonth|int(11)|Yes|ZERO||Registration month of the vehicle. |
|PRIMARY,INDEX|registrationyears|int(11)|No|||Registration year of the vehicle.|
| |damegedcar|varchar(25) |Yes|ZERO|||
| |green_epa_sticker|int(11) |Yes|ZERO|||
|INDEX  |power|int(11) |No|ZERO||Power of the vehicle.|
| |emissionclass|varchar(255|Yes|ZERO||Euro emissions standard.|
| |carcondition|varchar(255|Yes|ZERO|||
| |type|varchar(255|Yes|ZERO||Category of vehicle.(e.g car, Truck) |
| |warranty|varchar(25)|Yes|ZERO|||
| |engine_size|varchar(255) |Yes|ZERO||
| |engine_type|varchar(255) |Yes|ZERO||Kind of flue(e.g Diesel, Benzine).|
| |assembly|varchar(255) |Yes|ZERO|||
| INDEX |color|varchar(255) |Yes|ZERO||Color of the vehicle.|
| |insurance|varchar(255) |Yes|ZERO|||
| |location|text|Yes|ZERO||
| |description|text|Yes|ZERO||
| |latitude|double|Yes|ZERO||Latitude of address from where user is posting  the ads. For other network ads we have default value that is zero.|
| |longitude|double|Yes|ZERO||Longitude of address from where user is posting  the ads. For other network ads we have default value that is zero.|
| |city|varchar(150)|Yes|ZERO||From which city vehicle belongs to.  |
|INDEX  |postcode|int(6)|Yes|ZERO||From which Zip code vehicle belongs to. |
| |contact|varchar(15)|Yes|ZERO||Contact number of the registered users. If ads is from other network then it has no value.|
| |transmission|varchar(100)|Yes|ZERO||What kind of transmission vehicle have (eg. Manual, automatic)|
| |environment|varchar(100)|Yes|ZERO||
| |makeyear|varchar(255) |Yes|ZERO||
| |youtubelink|varchar(255) |Yes|ZERO||
| |countrycode|varchar(25)|Yes|ZERO||
| |streetname|varchar(255)|Yes|ZERO||From which street vehicle belongs to.|
| |streetnumber|varchar(255)|Yes|ZERO||From which street number vehicle belongs to.|
| |carfeatures|text|Yes|ZERO||In case of au2 ads we have car features. If ads are from other network then it is blank.|
| |carpostdate|datetime|Yes|ZERO||Date and Time when registered user have posted the ads. In case if ads is from other network we do not have any information about the the date and time. |
| |isactive|tinyint(4) |Yes|ZERO||If *isactive=0* means ads is active to get searched by other users. If *isactive=1* means user or admin has deactivate the car that means ad will not be visible on the search.|
| |isdeleted|BOOLEAN|Yes|ZERO||
| |issellstatus|tinyint(4)|Yes|ZERO||
| |is_highlighted|tinyint(4)|Yes|ZERO||
| |is_repeatedupload|tinyint(4)|Yes|ZERO||
| |is_topposition|tinyint(4)|Yes|ZERO||
| |is_bestresult|tinyint(4)|Yes|ZERO||
| |total_views|int(11)|Yes|ZERO||
| |total_comment|int(11)|Yes|ZERO||
| |total_like|int(11)|Yes|ZERO||
| |co2|text|Yes|ZERO||
| |co2_color_class|varchar(200)|Yes|ZERO||
| |Consumption|text|Yes|ZERO||
| |examination_month|int(11)|Yes|ZERO||
| |examination_year|int(11) |Yes|ZERO||
| |Version|varchar(200)|Yes|ZERO||
| |VAT|varchar(200)|Yes|ZERO||
| |image_source|varchar(200)|Yes|ZERO||
|UNIQUE |goal_url|varchar(200)|Yes|ZERO||
| |VB|varchar(200)|Yes|ZERO||
| |adnr|int(11|Yes|||
| |scrapper_id|int(11)|Yes|ZERO||
| |Company|varchar(500)|Yes|ZERO||
| |spider|varchar(500)|Yes|ZERO||
| |modification_time|DATETIME|Yes|ZERO| Whenever there is any update on row this takes the CURRENT_TIMESTAMP. We are using this column in the LOGSTASH script to update the current updated data in the table to ES document.|
| | Insertion_time |DATETIME|Yes|ZERO| Whenever we get data for the 1st time into tmp_tbl_cars table this column hold the 1st time insertion time value |




</details>
<details>
    <summary>Relations</summary> 

| Foreign table| Primary table| Joins| Description|
| -------------| -------------| -----| -----------|
|[tbl_car_images](https://github.com/Abhinandan12/Test/wiki/tbl_car_images)|tmp_tbl_cars||foriegnkey_tbl_car_images Foreign key constraint referencing *carid*. |
|[tbl_comments](https://github.com/Abhinandan12/Test/wiki/tbl_comments)|tmp_tbl_cars||tbl_comments_ibfk_2 Foreign key constraint referencing carid.|
|[tbl_favorites](https://github.com/Abhinandan12/Test/wiki/tbl_favorites)|tmp_tbl_cars||tbl_favorites_vehicle Foreign key constraint referencing carid.|
</details>
<details>
    <summary>Unique Keys</summary> 

| Key name| Columns| Description|
| --------| -------| -----------|
|goal_url|goal_url||
</details>
<details>
    <summary>Uses</summary> 
</details>
<details>
    <summary>Used By</summary> 

* [tbl_car_images](https://github.com/Abhinandan12/Test/wiki/tbl_car_images)
* [tbl_comments](https://github.com/Abhinandan12/Test/wiki/tbl_comments)
* [tbl_favorites](https://github.com/Abhinandan12/Test/wiki/tbl_favorites)
</details>
