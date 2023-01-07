**Description:** We run this procedure once we have data migrated from xtool DB to [tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars).If we have old data from previous run First It deletes all rows from [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts). Then It groups all the ads from table [tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars) by registrationyears,postcode,carmake,carmodel and each grouped ads are assign by ID(price range) with the help of the table [tbl_price_range](https://github.com/Abhinandan12/Test/wiki/tbl_price_range). And inserts all these grouped ads into [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts).

<details>
    <summary>Input/Output</summary> 

|Mode	|Name	|Data type|Description|
| ------| ------| --------| ----------|

</details>