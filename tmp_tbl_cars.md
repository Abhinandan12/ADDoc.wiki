**Description:**  All ads from xtool database are getting migrated into this table.We have [triggers](https://github.com/Abhinandan12/Test/wiki/Triggers) for delete,update and insert that sense the insertion, deletion and updation of cars in the tbl_tmp_cars table and updates the total_count in the [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts) table.


<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|PRIMARY |carid|int(11)|No|||Each ad is assigned with a unique number.|
| |userid|int(11)|No|||We have two kinds of ads.One which registered users of au2mobile are posting. For this case *userid* in this table is same as *u_id* of table [tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users) . Second kind of ads which we have from other networks in this case we have fixed *userid* that is **194** .|
| |cartitleurl|text|No|||
| |cartitlename|text|No|||
| |sellerttype|int(11)|No|||
|INDEX |carmake|varchar(255)|No|||
|INDEX |carmodel|varchar(255)|No|||
|INDEX |kilometers|int(11)|No|||
|INDEX  |price|int(255)|No|||
| |registrationmonth|int(11)|Yes|ZERO||
|PRIMARY,INDEX|registrationyears|int(11)|No|||
| |damegedcar|varchar(25) |Yes|ZERO||
| |green_epa_sticker|int(11) |Yes|ZERO||
|INDEX  |power|int(11) |No|ZERO||
| |emissionclass|varchar(255|Yes|ZERO||
| |carcondition|varchar(255|Yes|ZERO||
| |type|varchar(255|Yes|ZERO||
| |warranty|varchar(25)|Yes|ZERO||
| |engine_size|varchar(255) |Yes|ZERO||
| |engine_type|varchar(255) |Yes|ZERO||
| |assembly|varchar(255) |Yes|ZERO||
| INDEX |color|varchar(255) |Yes|ZERO||
| |insurance|varchar(255) |Yes|ZERO||
| |location|text|Yes|ZERO||
| |description|text|Yes|ZERO||
| |latitude|double|Yes|ZERO||
| |longitude|double|Yes|ZERO||
| |city|varchar(150)|Yes|ZERO||
|INDEX  |postcode|int(6)|Yes|ZERO||
| |contact|varchar(15)|Yes|ZERO||
| |transmission|varchar(100)|Yes|ZERO||
| |environment|varchar(100)|Yes|ZERO||
| |makeyear|varchar(255) |Yes|ZERO||
| |youtubelink|varchar(255) |Yes|ZERO||
| |countrycode|varchar(25)|Yes|ZERO||
| |streetname|varchar(255)|Yes|ZERO||
| |streetnumber|varchar(255)|Yes|ZERO||
| |carfeatures|text|Yes|ZERO||
| |carpostdate|datetime|Yes|ZERO||
| |isactive|tinyint(4) |Yes|ZERO||
| |isdeleted|tinyint(4)|Yes|ZERO||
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
|goal_url|goal_url||
</details>
<details>
    <summary>Uses</summary> 
</details>
<details>
    <summary>Used By</summary> 
</details>
