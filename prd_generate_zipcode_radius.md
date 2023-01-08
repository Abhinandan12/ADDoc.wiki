**Description:** This procedure is grouping the zip codes based on fixed radius and inserting all these grouped data into [tbl_zipcode_distance](https://github.com/Abhinandan12/Test/wiki/tbl_zipcode_distance).The procedure accepts inputs (p_zipcode,p_long,p_lat) and with the help of reference coordinate (p_long,p_lat) we are calculating four points. Following are the 4 points.
1. v_maxlat.
2. v_minlat
3. v_maxlon
4. v_minlon

Now after calculating these points from reference coordinate we check if any latitude and longitude from table [tbl_zipcodes](https://github.com/Abhinandan12/Test/wiki/tbl_zipcodes) are in between these four point. If yes we group those zip codes into a fixed Radius.

<details>
    <summary>Input/Output</summary> 

|Mode	|Name	|Data type|Description|
| ------| ------| --------| ----------|
|IN|p_zipcode|Float|Zipcode from table [tbl_zipcodes](https://github.com/Abhinandan12/Test/wiki/tbl_zipcodes).
|IN|p_long|Double|Longitude from table tbl_zipcodes.
|IN|p_lat|Double|Latitude from table tbl_zipcodes.
</details>

<details>
   <summary>Script</summary>


 </details>