```
zcat dump.sql.tar.gz | mysql -u $user -p $database
set global max_allowed_packet=1000000000;
```