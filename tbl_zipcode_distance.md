**Description:** tbl_zipcode_distance is created using a procedure, named [prd_generate_zipcode_radius](https://github.com/Abhinandan12/Test/wiki/prd_generate_zipcode_radius). This is the table that pre count the total zip codes that lie in a particular radius. tbl_zipcode_distance has been used for fast retrieval of cars, if only the postcode and radius filter gets selected on the website.


<details>
    <summary>Columns details</summary> 

| Key     | ColumnName | Data type | Null | Default | References | Description |
| ------- | ---------- | --------- | ---- | ------- | ---------- | ----------- |
| Primary | zipcode    | int(11)   | NO   | NULL    |            | Single Zipcode for reference.            |
|         | radius_10  | longtext  | NO   | NULL    |            |Group of Zip codes from reference zip within 10 KM radius.            |
|         | radius_20  | longtext  | NO   | NULL    |            |Group of Zip codes from reference zip within 20 KM radius.             |
|         | radius_50  | longtext  | NO   | NULL    |            |Group of Zip codes from reference zip within 50 KM radius.             |
|         | radius_100 | longtext  | NO   | NULL    |            |Group of Zip codes from reference zip within 100 KM radius.             |
|         | radius_150 | longtext  | NO   | NULL    |            |Group of Zip codes from reference zip within 150 KM radius.             |
|         | radius_200 | longtext  | NO   | NULL    |            |Group of Zip codes from reference zip within 200 KM radius.             |
|         | radius_300 | longtext  | NO   | NULL    |            |Group of Zip codes from reference zip within 300 KM radius.             |
|         | radius_400 | longtext  | NO   | NULL    |            |Group of Zip codes from reference zip within 400 KM radius.             |
|         | radius_500 | longtext  | NO   | NULL    |            |Group of Zip codes from reference zip within 500 KM radius.            |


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
