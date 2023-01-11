**Description:** Contains information of exchanged messages between buyer and sellers.





<details>
    <summary>Columns details</summary> 

| Key | ColumnName | Data type | Null | Default | References | Description|
| ----| ---| -------| -----| ---------| -------------| ------------------|
|Primary|msg_id |int(11)|No|||Numeric Id reference for each message.|
||vehicle_id |int(11)|No|||Ad id of for which user is exchanging  messages.|
||sender_id |int(11)|No||[tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)|User Id Who have send the message.|
||reciverid |int(11)|No||[tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)|User Id who have received the message.|
||seller_id |int(11)|No|||??|
||buyer_id |int(11)|No|||??|
||messagedesc |text|No|||Message description.|
||senddatetime |datetime|No|||Time of message sent.|
||isdeleted |tinyint(11)|No|0||??|
||status |varchar(255)|No|1||??|


</details>
<details>
    <summary>Relations</summary> 

| Foreign table| Primary table| Joins| Description|
| -------------| -------------| -----| -----------|
|tbl_messages|[tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)||tbl_messages_ibfk_2 Foreign key constraint referencing *u_id*.|
|tbl_messages|[tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)||tbl_messages_ibfk_3 Foreign key constraint referencing *u_id*.|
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

* [tbl_users](https://github.com/Abhinandan12/Test/wiki/tbl_users)
</details>
<details>
    <summary>Used By</summary> 
</details>
