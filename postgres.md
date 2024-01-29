## Admin

https://www.postgresql.org/docs/9.4/functions-admin.html#FUNCTIONS-ADMIN-DBOBJECT

Disk space used by the database with the specified name:
```sql
SELECT pg_size_pretty(pg_database_size('db_name'));
```

Total disk space used by the specified table, including all indexes and TOAST data:
```sql
SELECT pg_size_pretty(pg_total_relation_size('table_name'));
```
List databases:
```sql
SELECT datname FROM pg_database  
WHERE datistemplate = false;
```
Delete database (https://www.postgresql.org/docs/current/sql-dropdatabase.html):
```sql
DROP DATABASE name
```
