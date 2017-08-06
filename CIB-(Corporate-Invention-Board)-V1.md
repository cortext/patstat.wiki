### Design of the data model: 

The first step was creating a table with all the columns defined by ORBIS database, with the aims to import all the files and their data into this table. How is not too clear about the data types, then the columns were assigned like varchar type.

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
Before starting was necessary concatenate all the files into one, because otherwise the process would be more tedious because are a lot of files, for this the next Linux command was used: 

```
$ cat $(ls -t) > orbis_concat_all.txt  
```
By the way it was not a good solution, because the file was too big and is not useful when is required to upload the data to an external server how is our case. This is better to concatenate by smaller pieces, this is how was done. 

_**from 1 to 300 company.**_
```
 cat Orbis_Export_1_10.txt Orbis_Export_11_20.txt Orbis_Export_21_30.txt Orbis_Export_31_40.txt Orbis_Export_41_50.txt Orbis_Export_51_60.txt Orbis_Export_61_70.txt Orbis_Export_71_80.txt Orbis_Export_81_90.txt Orbis_Export_91_100.txt Orbis_Export_101_110.txt Orbis_Export_111_120.txt Orbis_Export_121_130.txt Orbis_Export_131_140.txt Orbis_Export_141_150.txt Orbis_Export_151_160.txt Orbis_Export_161_170.txt Orbis_Export_171_180.txt Orbis_Export_181_190.txt Orbis_Export_191_200.txt Orbis_Export_201_210.txt Orbis_Export_212_220.txt Orbis_Export_221_230.txt Orbis_Export_231_240.txt Orbis_Export_241_250.txt Orbis_Export_251_260.txt Orbis_Export_261_270.txt Orbis_Export_271_280.txt Orbis_Export_281_290.txt Orbis_Export_291_300.txt > Orbis_concat_1_300.txt
```
_**from 301 to 1000 company.**_
```
$ cat Orbis_Export_301_350.txt Orbis_Export_351_400.txt Orbis_Export_401_450.txt Orbis_Export_451_500.txt Orbis_Export_501_600.txt Orbis_Export_601_700.txt Orbis_Export_701_800.txt Orbis_Export_801_900.txt Orbis_Export_901_1000.txt > Orbis_concat_301_1000.txt
```
_**from 1001 to 1800 company.**_
```
$ cat Orbis_Export_1001_1100.txt Orbis_Export_1101_1200.txt Orbis_Export_1201_1300.txt Orbis_Export_1301_1800.txt > Orbis_concat_1001_1100.txt
```
_**from 1801 to 2300 company.**_
```
cat Orbis_Export_1801_1810.txt Orbis_Export_1811_1820.txt Orbis_Export_1821_1830.txt Orbis_Export_1831_1900.txt Orbis_Export_1901_1920.txt Orbis_Export_1921_1950.txt Orbis_Export_1951_2100.txt Orbis_Export_2101_2200.txt Orbis_Export_2201_2300.txt > Orbis_concat_1801_2300.txt
```
_**from 2301 to 3000 company.**_
```
cat Orbis_Export_2301_2400.txt Orbis_Export_2401_2500.txt Orbis_Export_2501_2700.txt Orbis_Export_2701_3000.txt > Orbis_concat_2301_3000.txt
```
_**from 3001 to 3500 company.**_
```
cat Orbis_Export_3001_3100.txt Orbis_Export_3101_3200.txt Orbis_Export_3201_3300.txt Orbis_Export_3301_3400.txt Orbis_Export_3401_3500.txt > Orbis_concat_3001_3500.txt
```
_**from 3501 to 4001 company.**_
```
cat Orbis_Export_3501_3600.txt Orbis_Export_3601_3700.txt Orbis_Export_3701_4000.txt Orbis_Export_4001_4151.txt > Orbis_concat_3501_4001.txt
```
Finally, with these files now can begin the import process with a "LOAD DATA LOCAL INFILE" statement. This has to be repeated for each file. _(When I insert the first file into the table I realized that the data was in a strange format, something like binary I don't know why.. maybe because I was trying to iterate over a txt file, but still, I'm not sure what happened)_

```sql
LOAD DATA LOCAL INFILE 'name_of_file.txt' INTO TABLE guo.guo_all_data
  CHARACTER SET UTF8
  FIELDS TERMINATED BY '\t'
  ESCAPED BY '"'
  IGNORE 1 LINES;
```

### Solution

I found a way to work with these and was inserting the file into mysql table, for example the table created previously, after I used the function export from dbeaver software and chose to export to a cvs file, check the box "binary to NULL", the line break was "\t" and proceed to export, then I imported the data again but now with the resulted csv from the export process and it worked pretty well. (The bad thing is that it is a long process that I could not finish for all the data, another thing that played against me was the Internet because always I tried to upload the data after a while it goes down, even so I continued with the task but not for all the data) 

The resulted concatenate files can be find here: [csv_cib2_raw_data_2017.zip](https://www.dropbox.com/s/jp25s5qzyrbipbp/csv_cib2_raw_data_2017.zip?dl=0)

```sql
LOAD DATA LOCAL INFILE 'exported_file.csv' INTO TABLE guo.guo_all_data
  CHARACTER SET UTF8
  FIELDS TERMINATED BY '\t'
  ESCAPED BY '"'
  IGNORE 1 LINES;
```
Delete some residuals

```sql
DELETE FROM guo_all_data WHERE mark = "??Mark";
DELETE FROM t_juan.guo_all_data WHERE mark = '﻿"Mark"	Company name';
DELETE FROM t_juan.guo_all WHERE bvd_id="BvD ID number";
DELETE FROM t_juan.guo_all WHERE bvd_id="GBGGLP1545" LIMIT 1;
```
Now create the guo_all table with the data inserted inside guo_all_data
```sql
CREATE TABLE guo_all AS
  SELECT * FROM guo_all_data WHERE mark <> "";
```
And the subsidary table too.
```sql
 CREATE TABLE subsidiary_all AS
 SELECT * FROM guo_all_data WHERE mark = "";
```
Clean the table guo_all
```sql
ALTER TABLE guo.guo_all DROP COLUMN subs_level ;
ALTER TABLE guo.guo_all DROP COLUMN subs_name ;
ALTER TABLE guo.guo_all DROP COLUMN subs_bvd_id ;
ALTER TABLE guo.guo_all DROP COLUMN subs_cnty_iso ;
ALTER TABLE guo.guo_all DROP COLUMN subs_nace ;
ALTER TABLE guo.guo_all DROP COLUMN subs_direct ;
ALTER TABLE guo.guo_all DROP COLUMN subs_total ;
ALTER TABLE guo.guo_all DROP COLUMN subs_status ;
ALTER TABLE guo.guo_all DROP COLUMN subs_info_source ;
ALTER TABLE guo.guo_all DROP COLUMN subs_info_posbl_change ;
ALTER TABLE guo.guo_all DROP COLUMN subs_city ;
ALTER TABLE guo.guo_all DROP COLUMN subs_type ;
ALTER TABLE guo.guo_all DROP COLUMN subs_info_date ;
ALTER TABLE guo.guo_all DROP COLUMN subs_operating_revenue_usd ;
ALTER TABLE guo.guo_all DROP COLUMN subs_no_employees ;
ALTER TABLE guo.guo_all DROP COLUMN subs_total_assets_usd ;
ALTER TABLE guo.guo_all DROP COLUMN mark ; */          
```
Clean the table subsidiary_all
```sql
ALTER TABLE guo.subsidiary_all DROP COLUMN mark ;
ALTER TABLE guo.subsidiary_all DROP COLUMN company_name ;
ALTER TABLE guo.subsidiary_all DROP COLUMN cnty_iso ;
ALTER TABLE guo.subsidiary_all DROP COLUMN guo_bvd_id ;
ALTER TABLE guo.subsidiary_all DROP COLUMN guo_name ;
ALTER TABLE guo.subsidiary_all DROP COLUMN entity_type ;
ALTER TABLE guo.subsidiary_all DROP COLUMN category ;
ALTER TABLE guo.subsidiary_all DROP COLUMN operating_revenue_usd ;
ALTER TABLE guo.subsidiary_all DROP COLUMN nace ;
ALTER TABLE guo.subsidiary_all DROP COLUMN nace_primary ;
ALTER TABLE guo.subsidiary_all DROP COLUMN nace_secondary ;
ALTER TABLE guo.subsidiary_all DROP COLUMN previous_company_name ;
ALTER TABLE guo.subsidiary_all DROP COLUMN no_subs ;
ALTER TABLE guo.subsidiary_all DROP COLUMN bvb_indep_indic ;
ALTER TABLE guo.subsidiary_all DROP COLUMN guo_nace ;
ALTER TABLE guo.subsidiary_all DROP COLUMN guo_direct ;
ALTER TABLE guo.subsidiary_all DROP COLUMN guo_total ;
ALTER TABLE guo.subsidiary_all DROP COLUMN guo_no_employees ;
ALTER TABLE guo.subsidiary_all DROP COLUMN guo_city ;
ALTER TABLE guo.subsidiary_all DROP COLUMN latitude ;
ALTER TABLE guo.subsidiary_all DROP COLUMN longitude ;
ALTER TABLE guo.subsidiary_all DROP COLUMN info_date_operating_revenue ;
ALTER TABLE guo.subsidiary_all DROP COLUMN net_income_eur ;
ALTER TABLE guo.subsidiary_all DROP COLUMN net_income_usd ;
ALTER TABLE guo.subsidiary_all DROP COLUMN info_date_total_assets ;
ALTER TABLE guo.subsidiary_all DROP COLUMN no_employees ;
ALTER TABLE guo.subsidiary_all DROP COLUMN date_info_no_employees ;
ALTER TABLE guo.subsidiary_all DROP COLUMN total_assets_eur ;
ALTER TABLE guo.subsidiary_all DROP COLUMN total_assets_usd ;
ALTER TABLE guo.subsidiary_all DROP COLUMN current_market_eur ;
ALTER TABLE guo.subsidiary_all DROP COLUMN current_market_usd ;
ALTER TABLE guo.subsidiary_all DROP COLUMN main_exchange ;
ALTER TABLE guo.subsidiary_all DROP COLUMN status_list ;
ALTER TABLE guo.subsidiary_all DROP COLUMN bvd_indep_indic ;
ALTER TABLE guo.subsidiary_all DROP COLUMN no_companies_corp_group ;
ALTER TABLE guo.subsidiary_all DROP COLUMN no_recorded_subs ;
ALTER TABLE guo.subsidiary_all DROP COLUMN main_production_site ;
ALTER TABLE guo.subsidiary_all DROP COLUMN main_distribution_site ;
ALTER TABLE guo.subsidiary_all DROP COLUMN main_domestic_cnty ;
ALTER TABLE guo.subsidiary_all DROP COLUMN main_foreign_cnty ;
```
Define the primary key for guo_all, was selected the bvd_id attribute because is the most normalized, and
of course unique.
```sql
ALTER TABLE guo.guo_all ADD CONSTRAINT guo_all_PK PRIMARY KEY (bvd_id);
```
The foreign key for subsidiary table
```sql
ALTER TABLE guo.subsidiary_all ADD CONSTRAINT subsidiary_all_guo_all_FK FOREIGN KEY (bvd_id) REFERENCES guo.guo_all(bvd_id) ;
```
At this point the diagram E-R is this:
![diagram](https://image.ibb.co/hLo8xF/diagram.png)

Create the description table for GUO
```sql
CREATE TABLE `guo_description` (
  `mark` varchar(100) DEFAULT NULL,
  `company_name` varchar(100) DEFAULT NULL,
  `cnty_iso` varchar(100) CHARACTER SET utf8 DEFAULT NULL,
  `bvd_id` varchar(100) DEFAULT NULL,
  `guo_bvd_id` varchar(100) DEFAULT NULL,
  `guo_name` varchar(100) DEFAULT NULL,
  `entity_type` varchar(100) DEFAULT NULL,
  `category` varchar(100) DEFAULT NULL,
  `status` varchar(100) DEFAULT NULL,
  `last_avail_year` varchar(100) DEFAULT NULL, 
  `operating_revenue_usd` varchar(100) DEFAULT NULL,
  `no_employees_last_year` varchar(100) DEFAULT NULL, 
  `types_accounts_avail` varchar(100) DEFAULT NULL,
  `reporting_basis` varchar(100) DEFAULT NULL,
  `primary_code_desc` longtext DEFAULT NULL,
  `bvd_major_sector` varchar(100) DEFAULT NULL,
  `nace` varchar(100) DEFAULT NULL,
  `nace_primary` varchar(100) DEFAULT NULL,
  `nace_secondary` varchar(100) DEFAULT NULL,
  `std_legal_form` varchar(100) DEFAULT NULL,
  `national_legal_form` varchar(100) DEFAULT NULL,
  `cons_code` varchar(100) DEFAULT NULL,
  `trade_description` longtext DEFAULT NULL,
  `products_services` longtext DEFAULT NULL,
  `recorded_subs` varchar(100) DEFAULT NULL,
  `no_companies_corp_group` varchar(100) DEFAULT NULL,
  `bvd_indep_indic` varchar(100) DEFAULT NULL,
  `main_domestic_cnty` varchar(100) DEFAULT NULL,
  `prev_company_name` varchar(100) DEFAULT NULL,
  `date_incorporation` varchar(100) DEFAULT NULL,
  `also_known_name` varchar(100) DEFAULT NULL,
  `status_orbis` varchar(100) DEFAULT NULL,
  `nace_main_section` varchar(100) DEFAULT NULL,
  `total_assest_usd` varchar(100) DEFAULT NULL,
  `no_employees` varchar(100) DEFAULT NULL,
  `current_market` varchar(100) DEFAULT NULL,
  `bvd_indep_indic` varchar(100) DEFAULT NULL,
  `description_history` longtext DEFAULT NULL,
  `history` longtext DEFAULT NULL,
  `primary_bussines_line` varchar(500) DEFAULT NULL,
  `main_activity` varchar(100) DEFAULT NULL,
  `main_products_services` varchar(500) DEFAULT NULL,
  `main_brands_names` varchar(500) DEFAULT NULL,
  `strategic_alliances` varchar(300) DEFAULT NULL,
  `main_foreign_cnty` varchar(100) DEFAULT NULL,
  `main_production_site` varchar(100) DEFAULT NULL,
  `main_distribution_site` varchar(100) DEFAULT NULL,
  `op_revenue_usd_last` varchar(100) DEFAULT NULL,
  `op_revenue_usd_yr_1` varchar(100) DEFAULT NULL,
  `op_revenue_usd_yr_2` varchar(100) DEFAULT NULL,
  `op_revenue_usd_yr_3` varchar(100) DEFAULT NULL,
  `op_revenue_usd_yr_4` varchar(100) DEFAULT NULL,
  `op_revenue_usd_yr_5` varchar(100) DEFAULT NULL,
  `cash_flow_last` varchar(100) DEFAULT NULL,
  `cash_flow_1` varchar(100) DEFAULT NULL,
  `cash_flow_2` varchar(100) DEFAULT NULL,
  `cash_flow_3` varchar(100) DEFAULT NULL,
  `cash_flow_4` varchar(100) DEFAULT NULL,
  `cash_flow_5` varchar(100) DEFAULT NULL,
  `profit_margin_last` varchar(100) DEFAULT NULL,
  `profit_margin_1` varchar(100) DEFAULT NULL,
  `profit_margin_2` varchar(100) DEFAULT NULL,
  `profit_margin_3` varchar(100) DEFAULT NULL,
  `profit_margin_4` varchar(100) DEFAULT NULL,
  `profit_margin_5` varchar(100) DEFAULT NULL,
  `major_competitor` varchar(100) DEFAULT NULL,
  `major_copetitor_bvd_id` varchar(100) DEFAULT NULL,
  `guo_cnty_iso` varchar(100) DEFAULT NULL,
  `guo_city` varchar(100) DEFAULT NULL,
  `guo_lei` varchar(100) DEFAULT NULL,
  `guo_type` varchar(100) DEFAULT NULL,
  `guo_nace` varchar(100) DEFAULT NULL,
  `guo_direct` varchar(100) DEFAULT NULL,
  `guo_total` varchar(100) DEFAULT NULL,
  `guo_total_assets` varchar(100) DEFAULT NULL,
  `guo_no_employees` varchar(100) DEFAULT NULL,
  `subs_comments` longtext DEFAULT NULL,
  `no_recorded_subs` varchar(100) DEFAULT NULL,
  `branch_name` varchar(100) DEFAULT NULL,
  `branch_bvd_id` varchar(100) DEFAULT NULL,
  `branch_cnty_iso` varchar(100) DEFAULT NULL,
  `branch_city` varchar(100) DEFAULT NULL,
  `branch_nace` varchar(100) DEFAULT NULL,
  `branch_op_revenue_usd` varchar(100) DEFAULT NULL,
  `branch_op_revenue_usd` varchar(100) DEFAULT NULL,
  `branch_no_employees` varchar(100) DEFAULT NULL,
  `headquarters_name` varchar(100) DEFAULT NULL,
  `headquarters_bvd_id` varchar(100) DEFAULT NULL,
  `headquarters_cnty` varchar(100) DEFAULT NULL,
  `headquarters_lei` varchar(100) DEFAULT NULL,
  `headquarters_city` varchar(100) DEFAULT NULL,
  `headquarters_nace` varchar(100) DEFAULT NULL,
  `headquarters_nace_desc` longtext DEFAULT NULL,  
  `headquarters_op_revenue_usd` varchar(100) DEFAULT NULL,
  `no_patents_appln` varchar(100) DEFAULT NULL,
  `no_prioty_patents` varchar(100) DEFAULT NULL,
  `patents_applicants` varchar(100) DEFAULT NULL,
  `no_patents` varchar(100) DEFAULT NULL,
)
```