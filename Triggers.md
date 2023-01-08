

| **Trigger Name** | **Event** | **Table** | **Timing**|**Description**|
|------------------|-----------|-----------|-----------|----------|
|trg_tmp_tbl_cars_ai|Insert|[tmp_tbl_cars](https://github.com/Abhinandan12/Test/wiki/tmp_tbl_cars)|After|When a row gets inserted into *tmp_tbl_cars* this trigger gets invoke and to the following. First it checks for the combination(group by *postcode*, *registrationyears*, *carmake*, *carmodel*, *price_id*) of inserting ads exits in the tbl_preloaded_counts.if that inserting combination does not exits then insert that combination in *tbl_preloaded_counts* with total_count 1.if that inserting combination does exits then just update the *total_count* in [tbl_preloaded_counts](https://github.com/Abhinandan12/Test/wiki/tbl_preloaded_counts)of already existing combination.
|trg_tmp_tbl_cars_ad|Delete|tmp_tbl_cars|After|
|trg_tmp_tbl_cars_au|Update|tmp_tbl_cars|After|