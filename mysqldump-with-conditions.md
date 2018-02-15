>mysqldump -uuser -ppassword database --where "color='red'" > dump_file.sql

>mysqldump -uuser -ppassword database table_name --where "color='red'" > dump_file.sql

>mysqldump -uuser -ppassword database table_name --where="1 limit 1000000" > dump_file.sql