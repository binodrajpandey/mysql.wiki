1. Login to mysql
`mysql -u root -p`
2. Show users
```
 select Host, User from mysql.user;
+-----------+---------------+
| Host      | User          |
+-----------+---------------+
| %         | root          |
| localhost | mysql.session |
| localhost | mysql.sys     |
| localhost | root          |
+-----------+---------------+
```
3. Create user
```
create user 'binod'@'localhost' identified by 'password';
Query OK, 0 rows affected (0.06 sec)

mysql> select Host, User from mysql.user;
+-----------+---------------+
| Host      | User          |
+-----------+---------------+
| %         | root          |
| localhost | binod         |
| localhost | mysql.session |
| localhost | mysql.sys     |
| localhost | root          |
+-----------+---------------+
```
4. Grant privileges
```
mysql> GRANT ALL PRIVILEGES ON usergram_webapps_client.* TO 'binod'@'localhost';
mysql> GRANT INSERT, SELECT, UPDATE, DELETE  ON usergram_webapps_client.* To 'binod'@'localhost';
Query OK, 0 rows affected, 1 warning (0.02 sec)
mysql> Flush privilages;
```
5. Drop user
```
mysql> drop user 'random'@'localhost';
Query OK, 0 rows affected (0.01 sec)
```
6. Exit
```
mysql> quit;
Bye
```
