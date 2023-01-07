## Au2 DB Table Details and its status.

| **Tables Name**      | **Status** | **Description**                                                    | **Created By** |
| -------------------- | ---------- | ------------------------------------------------------------------ |-----------------|
| advertisements       | inactive   |                                                                    |
| engine               | inactive   |                                                                    |
| sample_cars_struct   | inactive   |                                                                    |
| [tbl_adminusers](https://github.com/Abhinandan12/Test/wiki/tbl_adminusers)       | active     | This table contains the login details of admin.                    |
| tbl_carfeatures      | active     | This table contains the car features with multiple language.       |
| tbl_cars_duplicates  | inactive   |                                                                    |
| tbl_car_images       | inactive   |                                                                    |
| tbl_car_owner        | active     | Which car belongs to which user? Related using user_id and car_id. |
| tbl_colors           | active     | Models and its color in multiple language.                         |
| tbl_comments         | active     | Users Comment                                                      |
| tbl_contacts         | active     | Contains all details through contact form.                         |
| tbl_country          | active     | Country name, Nick name, and phone code.                           |
| tbl_data_images      | inactive   |                                                                    |
| tbl_distance         | active     | Contains predefined Radius.                                        |
| tbl_favorites        | active     | Contains favourite ads of users with date and time.                |
| tbl_featurespayment  | inactive   |                                                                    |
| tbl_like_comments    | active     | It contains users' comments with comment id. Does that comment of the user being liked? |
| tbl_likes            | active     | Details about which ad has been liked by which user.               |
| tbl_manufactures     | active     | Contains information about manufactures in multiple languages.    |
| tbl_messages         | active     | Contains information of exchanged messages between buyer and sellers.|
| tbl_models           | active           | Models of ads in multiple languages.                                                                    |
| tbl_pincode          | inactive           |                                                                    |
| [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts) | active|stores pre counted total displayed in the main page.The main page filters combination has been used in this table for calculating cars total.Here each combination is identified by the price range.There is a procedure to generate the preload_count,To generate the entire preload count table, there is a procedure called prc_insert_update_trg_tml_tbl_cars.|
| tbl_price_range      | active           | Each price range is defined in the tbl_price_range table, its key is being used in tbl_preloaded_count table as foreign key.                                                                   |
| tbl_reset_token      | active           |                                                                    |
| tbl_scrapper_record  |                  |                                                                    |
| tbl_user_activation  | active           |                                                                    |
| tbl_users            | active           |                                                                    |
| tbl_viewsdetails     |                  |                                                                    |
| tbl_zipcode_distance |  active          | tbl_zipcode_distance is created using a  procedure, named prc_generate_zipcode_distance. This is the table that pre count the total postcodes that lie in a particular radius. tbl_zipcode_distance has been used for fast retrieval of cars, if only the postcode and radius filter gets selected.                                                                   |
| tbl_zipcodes         |  active         | Tbl_zipcode is a predefined table for postcode and its relevant latitude and longitude values.                |
| test_data            |                  |                                                                    |
| tmp_tbl_car_change   |                  |                                                                    |
| tmp_tbl_cars         |   active         |We have triggers for delete,update and insert that sense the insertion, deletion and updation of cars in the tbl_tmp_cars table and recount the total count in the tbl_preload_count table                                                                    |
| user_cars            |                  |                                                                    |
| zcars                |                  |                                                                    |
| zip_coordinates      |                  |                                                                    |
