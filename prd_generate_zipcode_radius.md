**Description:** This procedure is grouping the zip codes based on fixed radius and inserting all these grouped data into [tbl_zipcode_distance](https://github.com/Abhinandan12/Test/wiki/tbl_zipcode_distance).The procedure accepts inputs (p_zipcode,p_long,p_lat) and with the help of reference point (p_long,p_lat) we are calculating four more coordinates. Following are the 4 coordinates.
1. v_maxlat.
2. v_minlat
3. v_maxlon
4. v_minlon

![image](https://user-images.githubusercontent.com/21225083/211158700-cc2210dd-1a5b-4490-a24b-ab774ec135da.png)

Now after calculating the these coordinates from reference points we check if any latitude and longitude from table [tbl_zipcodes](https://github.com/Abhinandan12/Test/wiki/tbl_zipcodes) are in between these four coordinates. If yes we group those zip codes into a fixed distance.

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