Design of the data model: 

The first step was create a table with all the columns defined by ORBIS database, with the aims to 
import all the files and their data into this table. How is not too clear about the data types, then the 
columns were assigned like varchar type.

```sql
CREATE TABLE `guo_all_data` (
  `mark` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `company_name` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `cnty_iso` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `bvd_id` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `guo_bvd_id` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `guo_name` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `entity_type` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `category` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `operating_revenue_usd` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `nace` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `nace_primary` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `nace_secondary` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `previous_company_name` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `no_subs` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_level` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_name` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_bvd_id` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_cnty_iso` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_nace` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_direct` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_total` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_status` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_info_source` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_info_posbl_change` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_city` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_type` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_info_date` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_operating_revenue_usd` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_no_employees` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `subs_total_assets_usd` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `bvb_indep_indic` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `guo_nace` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `guo_direct` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `guo_total` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `guo_no_employees` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `guo_city` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `latitude` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `longitude` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `info_date_operating_revenue` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `net_income_eur` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `net_income_usd` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `info_date_total_assets` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `no_employees` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `date_info_no_employees` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `total_assets_eur` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `total_assets_usd` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `current_market_eur` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `current_market_usd` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `main_exchange` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `status_list` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `bvd_indep_indic` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `no_companies_corp_group` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `no_recorded_subs` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `main_production_site` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `main_distribution_site` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `main_domestic_cnty` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `main_foreign_cnty` varchar(100) CHARACTER SET utf8 DEFAULT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf16;
```
Before start was necessary concatenate all the files into one, because otherwise the process would be more tedious because are a lot of files, for this the next linux command was used: 

```
cat $(ls -t) > orbis_concat_all  
```
By the way it was not a good solution, because the file was too big and is not useful when is required upload the data to a external server how is our case.