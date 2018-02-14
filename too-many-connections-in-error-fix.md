```mysql
set global max_connections = 512;
Query OK, 0 rows affected (0.00 sec)

select @@global.max_connections;

+-------------------------------+
| @@global.max_connections      |
+-------------------------------+
|                           512 |
+-------------------------------+
1 row in set (0.00 sec){.console}