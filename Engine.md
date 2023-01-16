**Description:** 


<details>
    <summary>Columns details</summary> 

| Key     | ColumnName         | DataType   | Null | Defult | Reference | Description |
| ------- | ------------------ | ---------- | ---- | ------ | --------- | ----------- |
| Primary | carid              | int(11)    | NO   | NULL   |           |             |
|         | image_source       | text       | YES  | NULL   |           |             |
|         | transmission       | text       | YES  | NULL   |           |             |
|         | VB                 | text       | YES  | NULL   |           |             |
|         | examination_year   | text       | YES  | NULL   |           |             |
|         | registrationyears  | text       | YES  | NULL   |           |             |
|         | VAT                | text       | YES  | NULL   |           |             |
|         | registrationmonth  | text       | YES  | NULL   |           |             |
|         | Consumption        | text       | YES  | NULL   |           |             |
|         | Source             | text       | YES  | NULL   |           |             |
|         | city               | text       | YES  | NULL   |           |             |
|         | carmake            | text       | YES  | NULL   |           |             |
|         | countrycode        | text       | YES  | NULL   |           |             |
|         | carmodel           | text       | YES  | NULL   |           |             |
|         | postcode           | text       | YES  | NULL   |           |             |
|         | emissionsclass     | text       | YES  | NULL   |           |             |
|         | kilometers         | text       | YES  | NULL   |           |             |
|         | color              | text       | YES  | NULL   |           |             |
|         | Time               | text       | YES  | NULL   |           | ??            |
|         | Company            | text       | YES  | NULL   |           |             |
|         | StartAt            | text       | YES  | NULL   |           | ??            |
|         | goal_url           | text       | YES  | NULL   |           |             |
|         | sellertype         | text       | YES  | NULL   |           |             |
|         | spider             | text       | YES  | NULL   |           |             |
|         | engine_type        | text       | YES  | NULL   |           |             |
|         | co2                | text       | YES  | NULL   |           |             |
|         | damegedcar         | text       | YES  | NULL   |           |             |
|         | co2_color_class    | text       | YES  | NULL   |           |             |
|         | power              | text       | YES  | NULL   |           |             |
|         | Street             | text       | YES  | NULL   |           |             |
|         | price              | text       | YES  | NULL   |           |             |
|         | examination_month  | text       | YES  | NULL   |           |             |
| Unique  | Url                | text       | YES  | NULL   |           |             |
|         | Saled              | text       | YES  | NULL   |           |If *Saled=No AND processed=0* means ad is not migrated into au2DB.If *Saled=Yes AND processed=1* means ad is not migrated into au2DB.|
|         | Version            | text       | YES  | NULL   |           |  ??           |
|         | cartitlename       | text       | YES  | NULL   |           |             |
|         | cartitleurl        | text       | YES  | NULL   |           |             |
|         | userid             | text       | YES  | NULL   |           | ??            |
|         | country            | text       | YES  | NULL   |           |             |
|         | Email              | text       | YES  | NULL   |           |             |
|         | Phone              | text       | YES  | NULL   |           |             |
|         | Features           | text       | YES  | NULL   |           |             |
|         | creation_processed | tinyint(1) | NO   | 0      |           |   ??          |
|         | processed          | tinyint(1) | NO   | 0      |           |if *Saled=No AND processed=0* means ad is not migrated into au2DB.If *Saled=Yes AND processed=1* means ad is not migrated into au2DB. |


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
|unique_url|Url||
</details>
<details>
    <summary>Uses</summary> 
</details>
<details>
    <summary>Used By</summary> 
</details>
