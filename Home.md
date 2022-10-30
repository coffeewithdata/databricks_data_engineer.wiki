databricks data engineer certification


## Overview :

Deltalake is used to build the Lakehouse 
Lakehouse can be used as data warehouse and also for data science 

cluster types : all purpose  cluster , job cluster

Node book support python,scala,sql and R

Course notes : 
  https://github.com/databricks-academy/data-engineering-with-databricks-english 

Git:

Databrciks workspace  can be configured with  git.   Node book in workspace can be pushed to github for maintaining  versions


One nodebook content can be imported to another node book by running run ./nodebook2import




## Delta Lake

Delta Lake is the optimized storage layer that provides the foundation for storing data and tables in the Databricks Lakehouse Platform. Delta Lake is open source software that extends Parquet data files with a file-based transaction log for ACID transactions and scalable metadata handling.

Its is optimized for cloud storage

It support ACID in cloud storage

It support 
     `insert,update,delete,create and merge statement`


Assert statement can be used for checking table/column availability in the delta lake

Small file can be merged in deltalake with optimize command 

describe history table will provided complete history changes ddl in a table

It support common table expression 


view vs temp view vs global temp view 

Temp view can't be accessed in other session or other notebook

global temp table available till server re-start and it can be accessed in all the session/notebook


   `select * from json.'path/to/json/file/*'`

after from fileformat need to be provided to read the specific file type.


Describe extended|detail <table_name> can be used to get complete table property


Deep clone vs shallow clone 

create table emp_clone deep clone emp. this   It will complete data, medta data from emp to emp_clone

creata table emp_clone shallow clone emp.  this will be quick and it will not copy complete data, insted it will copy only trnsaction log.

Both option will update the data in new table only and not on original table.

Count_if will the value based on the condition, example take non-null value in a column.


Array function ; explore,colect_set,[pivot](https://github.com/databricks-academy/data-engineering-with-databricks-english/blob/published/04%20-%20ETL%20with%20Spark%20SQL/DE%204.7%20-%20Advanced%20SQL%20Transformations.sql)


## Python for spark SQL


spark.sql is used for executing the query and display used for show the data


## Incremental Data Processing


Incremental data from cloud storage can be loaded to delta lake with **AUTO loader**. .  This internally use spark structured streaming to load the streaming incremental data. 

streaming can be triggered on specific time or  always can be run

## Multi-Hop Arch in Lakehouse


Data quality :  Bronze, silver, and gold

Bronze - is just raw data 
Silver 0 processed and cleaned ETL data
Gold - its processed BI like data set and reporting can use it

Real time data warehouse can be build with delta lake 

Unity catalog can be used for provide necessary permission to cloud resources 















