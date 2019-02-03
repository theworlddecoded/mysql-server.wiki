## If you do not have the data structure of table

## If you have the structure backup and you need only the data
check settings: innodb_file_per_table=1
```
select @@GLOBAL.innodb_file_per_table;
```

```mysql
ALTER TABLE table_name DISCARD TABLESPACE;
```

#### copy&paste .idb file in database folder 
```less
/var/lib/mysql/
```

```mysql
ALTER TABLE table_name IMPORT TABLESPACE;
```
In case of this error:
```mysql
ERROR 1812 (HY000): Tablespace is missing for table
```
Mysql cannot see that file , check permisions for .idb that you just added
```
when finish , mysqldump all database & import it again 
This will avoid problems for execution of some queries
```