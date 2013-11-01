##### VPC
```
...
```
##### RDS
```
1. mysqldump current db data
2. import into a vpc public rds
3. set ec2 mysql master
4. create slave user for rds
5. run the command on rds mysql client command
CALL mysql.rds_set_external_master (
  host_name
  , host_port
  , replication_user_name
  , replication_user_password
  , mysql_binary_log_file_name
  , mysql_binary_log_file_location
  , ssl_encryption
);
6. is it work?
```