**Description:** We run this procedure once we have data migrated from xtool DB to [tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars).If we have old data from previous run First It deletes all rows from [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts). Then It groups all the ads from table [tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars) by *registrationyears*,*postcode*,*carmake*,*carmodel* and each grouped ads are assign by *ID*(price range) with the help of the table [tbl_price_range](https://github.com/Abhinandan12/Test/wiki/tbl_price_range) and inserts all these grouped ads into [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts).

<details>
    <summary>Input/Output</summary> 

|Mode	|Name	|Data type|Description|
| ------| ------| --------| ----------|

</details>

<details>
   <summary>Script</summary>


       BEGIN
       delete from tbl_preloaded_counts;
       insert into tbl_preloaded_counts
       select  b.id,a.registrationyears,a.postcode,a.carmake,a.carmodel,count(1) from tmp_tbl_cars a, tbl_price_range b where a.price>=b.price_from and 
       a.price<b.price_to and a.isactive=0 group by a.registrationyears,a.postcode,b.id,a.carmake,a.carmodel;
       END

 </details>