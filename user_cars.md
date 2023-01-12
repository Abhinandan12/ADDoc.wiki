**Description:** This table contains ads details posted by registered  users on website.


<details>
    <summary>Columns details</summary> 

| Key     | ColumnName        | Data Type    | Null | Default | Reference | Description |
| ------- | ----------------- | ------------ | ---- | ------- | --------- | ----------- |
| Primary | carid             | int(11)      | NO   | NULL    |           |             |
|         | userid            | int(11)      | NO   | NULL    |           |             |
|         | cartitleurl       | text         | NO   | NULL    |           |             |
|         | cartitlename      | text         | NO   | NULL    |           |             |
|         | sellerttype       | int(11)      | NO   | NULL    |           |             |
|         | carmake           | varchar(255) | NO   | NULL    |           |             |
|         | carmodel          | varchar(255) | NO   | NULL    |           |             |
|         | kilometers        | int(11)      | NO   | NULL    |           |             |
|         | price             | int(11)      | NO   | NULL    |           |             |
|         | registrationmonth | varchar(255) | YES  | NULL    |           |             |
|         | registrationyears | varchar(255) | NO   | NULL    |           |             |
|         | damegedcar        | varchar(25)  | YES  | NULL    |           |             |
|         | green_epa_sticker | int(11)      | YES  | NULL    |           |             |
|         | power             | int(11)      | NO   | NULL    |           |             |
|         | emissionclass     | varchar(255) | YES  | NULL    |           |             |
|         | carcondition      | varchar(255) | YES  | NULL    |           |             |
|         | type              | varchar(255) | YES  | NULL    |           |             |
|         | warranty          | varchar(25)  | YES  | NULL    |           |             |
|         | engine_size       | varchar(255) | YES  | NULL    |           |             |
|         | engine_type       | varchar(255) | YES  | NULL    |           |             |
|         | assembly          | varchar(255) | YES  | NULL    |           |             |
|         | color             | varchar(255) | YES  | NULL    |           |             |
|         | insurance         | varchar(255) | YES  | NULL    |           |             |
|         | location          | text         | YES  | NULL    |           |             |
|         | description       | text         | YES  | NULL    |           |             |
|         | latitude          | double       | YES  | NULL    |           |             |
|         | longitude         | double       | YES  | NULL    |           |             |
|         | city              | varchar(150) | YES  | NULL    |           |             |
|         | postcode          | int(11)      | YES  | NULL    |           |             |
|         | contact           | varchar(15)  | YES  | NULL    |           |             |
|         | transmission      | varchar(100) | YES  | NULL    |           |             |
|         | environment       | varchar(100) | YES  | NULL    |           |             |
|         | makeyear          | varchar(255) | YES  | NULL    |           |             |
|         | youtubelink       | varchar(255) | YES  | NULL    |           |             |
|         | countrycode       | varchar(25)  | YES  | NULL    |           |             |
|         | streetname        | varchar(255) | YES  | NULL    |           |             |
|         | streetnumber      | varchar(255) | YES  | NULL    |           |             |
|         | carfeatures       | text         | YES  | NULL    |           |             |
|         | carpostdate       | datetime     | YES  | NULL    |           |             |
|         | isactive          | tinyint(4)   | YES  | NULL    |           |             |
|         | isdeleted         | tinyint(4)   | YES  | NULL    |           |             |
|         | issellstatus      | tinyint(4)   | YES  | NULL    |           |             |
|         | is_highlighted    | tinyint(4)   | YES  | 0       |           |             |
|         | is_repeatedupload | tinyint(4)   | YES  | 0       |           |             |
|         | is_topposition    | tinyint(4)   | YES  | 0       |           |             |
|         | is_bestresult     | tinyint(4)   | YES  | 0       |           |             |
|         | total_views       | int(11)      | YES  | NULL    |           |             |
|         | total_comment     | int(11)      | YES  | NULL    |           |             |
|         | total_like        | int(11)      | YES  | NULL    |           |             |
|         | co2               | text         | NO   | NULL    |           |             |
|         | co2_color_class   | varchar(200) | YES  | NULL    |           |             |
|         | Consumption       | text         | NO   | NULL    |           |             |
|         | examination_month | int(11)      | YES  | NULL    |           |             |
|         | examination_year  | int(11)      | YES  | NULL    |           |             |
|         | Version           | varchar(200) | YES  | NULL    |           |             |
|         | VAT               | varchar(200) | YES  | NULL    |           |             |
|         | image_source      | varchar(200) | YES  | NULL    |           |             |
|         | goal_url          | varchar(200) | YES  | NULL    |           |             |
|         | VB                | varchar(200) | YES  | NULL    |           |             |
|         | adnr              | int(11)      | NO   | NULL    |           |             |
|         | scrapper_id       | int(11)      | YES  | 0       |           |             |
|         | Company           | varchar(500) | YES  | NULL    |           |             |
|         | coordPoint        | geometry     | YES  | NULL    |           |             |
|         | coord_point       | point        | YES  | NULL    |           |             |
|         | vehicle_id        | int(11)      | NO   | NULL    |           |             |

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
