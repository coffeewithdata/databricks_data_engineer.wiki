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

It support insert,update,delete,create and merge statement


Assert statement can be used for checking table/column availability in the delta lake

Small file can be merged in deltalake with optimize command 

describe history table will provided complete history changes ddl in a table

It support common table expression 


view vs temp view vs global temp view 

Temp view can't be accessed in other session or other notebook

global temp table available till server re-start and it can be accessed in all the session/notebook


