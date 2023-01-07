| **Procedure Name**| **Description**| **Created By**|
| --------------| -----------| ----------|
|[prc_add_subtract_preload_count](https://github.com/Abhinandan12/Test/wiki/prc_add_subtract_preload_count)|||
|prc_generate_zipcode_distance|We are using this Procedure to call [prd_generate_zipcode_radius](https://github.com/Abhinandan12/Test/wiki/prd_generate_zipcode_radius).In the script we are using **CURSOR** to fetch one by one row of table [tbl_zipcodes](https://github.com/Abhinandan12/Test/wiki/tbl_zipcodes) and calling the Procedure [prd_generate_zipcode_radius](https://github.com/Abhinandan12/Test/wiki/prd_generate_zipcode_radius) with the parameters *zipcode*, *lon* , *lat*. ||
|prc_insert_change_cars|||
|[prc_insert_update_trg_tml_tbl_cars](https://github.com/Abhinandan12/Test/wiki/prc_insert_update_trg_tml_tbl_cars)|We run this procedure once we have data migrated from xtool DB to [tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars).If we have old data from previous run First It deletes all rows from [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts). Then It groups all the ads from table [tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars) by *registrationyears*,*postcode*,*carmake*,*carmodel* and each grouped ads are assign by *ID*(price range) with the help of the table [tbl_price_range](https://github.com/Abhinandan12/Test/wiki/tbl_price_range) and inserts all these grouped ads into [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts).||
|prc_recalculate_preload_count|||
|[prd_generate_zipcode_radius](https://github.com/Abhinandan12/Test/wiki/prd_generate_zipcode_radius)|||


