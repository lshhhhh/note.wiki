```sql
SELECT col1, CONCAT_WS(',', COLLECT_SET(col2)) 
FROM table
GROUP BY col1;
```

```sql
SELECT *
FROM table 
DISTRIBUTE BY RAND()  
SORT BY RAND() 
LIMIT 100000;
```