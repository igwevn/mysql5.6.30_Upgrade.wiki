Welcome to the mysql5.6.30_Upgrade wiki!
[root@rhel5 ~]# mysql -u root -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.6.30 MySQL Community Server (GPL)
mysql>
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| test               |
+--------------------+
4 rows in set (0.06 sec)

mysql> create database fms_test;
Query OK, 1 row affected (0.00 sec)

mysql> use fms_test;
Database changed
mysql>
mysql>
mysql>
mysql> create user 'ntemlong'@'localhost' IDENTIFIED BY 'password';
Query OK, 0 rows affected (0.08 sec)

mysql> GRANT ALL ON *.* TO 'ntemlong'@'localhost' WITH GRANT OPTION;
Query OK, 0 rows affected (0.00 sec)

mysql> SHOW DATABAES;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'DATABAES' at line 1
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| fms_test           |
| mysql              |
| performance_schema |
| test               |
+--------------------+
5 rows in set (0.00 sec)

mysql> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.00 sec)

mysql> EXIT
Bye
[root@rhel5 ~]# mysqldump -u root -p --add-drop-table --single-transaction --routines --events --all-databases --force > data-for-upgrade07232016.sql
Enter password:
[root@rhel5 ~]# ll
total 708
-rw------- 1 root root   1369 Jul 23 12:00 anaconda-ks.cfg
-rw-r--r-- 1 root root 649330 Jul 23 14:57 data-for-upgrade07232016.sql
[root@rhel5 ~]# cp -R /etc/my.cnf /etc/my.cnf-5.6.30
[root@rhel5 ~]# cp -R /var/lib/mysql /var/lib/mysql-5.6.30
cp: cannot stat `/var/lib/mysql': No such file or directory

[root@rhel5 ~]# cp -R /etc/mysql/ /etc/mysql-5.6.30-conf
cp: cannot stat `/etc/mysql/': No such file or directory
[root@rhel5 ~]#  /usr/local/mysql/bin/mysqladmin -u root -p shutdown
Enter password:
[root@rhel5 ~]#
[root@rhel5 ~]# cd /usr/local/
[root@rhel5 local]# ll
total 614660

lrwxrwxrwx  1 root  root         34 Jul 23 13:21 mysql -> mysql-5.6.30-linux-glibc2.5-x86_64
drwxr-xr-x 13 root  mysql      4096 Jul 23 13:28 mysql-5.6.30-linux-glibc2.5-x86_64
-rw-rw-r--  1 user1 user1 314592758 Jul 23 12:40 mysql-5.6.30-linux-glibc2.5-x86_64.tar.gz
-rw-rw-r--  1 user1 user1 314091873 Jul 23 12:40 mysql-5.6.31-linux-glibc2.5-x86_64.tar.gz

[root@rhel5 local]# tar xvzf mysql-5.6.31-linux-glibc2.5-x86_64.tar.gz

[root@rhel5 local]# ll
total 614668
drwxr-xr-x  2 root  root       4096 May 11  2011 bin

lrwxrwxrwx  1 root  root         34 Jul 23 13:21 mysql -> mysql-5.6.30-linux-glibc2.5-x86_64
drwxr-xr-x 13 root  mysql      4096 Jul 23 13:28 mysql-5.6.30-linux-glibc2.5-x86_64
-rw-rw-r--  1 user1 user1 314592758 Jul 23 12:40 mysql-5.6.30-linux-glibc2.5-x86_64.tar.gz
drwxr-xr-x 13 root  root       4096 Jul 23 15:03 mysql-5.6.31-linux-glibc2.5-x86_64
-rw-rw-r--  1 user1 user1 314091873 Jul 23 12:40 mysql-5.6.31-linux-glibc2.5-x86_64.tar.gz

[root@rhel5 local]# mv mysql mysql.07232016
[root@rhel5 local]# ll
total 614668
drwxr-xr-x  2 root  root       4096 May 11  2011 bin
lrwxrwxrwx  1 root  root         34 Jul 23 13:21 mysql.07232016 -> mysql-5.6.30-linux-glibc2.5-x86_64
drwxr-xr-x 13 root  mysql      4096 Jul 23 13:28 mysql-5.6.30-linux-glibc2.5-x86_64
-rw-rw-r--  1 user1 user1 314592758 Jul 23 12:40 mysql-5.6.30-linux-glibc2.5-x86_64.tar.gz
drwxr-xr-x 13 root  root       4096 Jul 23 15:03 mysql-5.6.31-linux-glibc2.5-x86_64
-rw-rw-r--  1 user1 user1 314091873 Jul 23 12:40 mysql-5.6.31-linux-glibc2.5-x86_64.tar.gz

[root@rhel5 local]# ln -s mysql-5.6.31-linux-glibc2.5-x86_64 mysql
[root@rhel5 local]# ll
t

lrwxrwxrwx  1 root  root         34 Jul 23 15:04 mysql -> mysql-5.6.31-linux-glibc2.5-x86_64
lrwxrwxrwx  1 root  root         34 Jul 23 13:21 mysql.07232016 -> mysql-5.6.30-linux-glibc2.5-x86_64
drwxr-xr-x 13 root  mysql      4096 Jul 23 13:28 mysql-5.6.30-linux-glibc2.5-x86_64
-rw-rw-r--  1 user1 user1 314592758 Jul 23 12:40 mysql-5.6.30-linux-glibc2.5-x86_64.tar.gz
drwxr-xr-x 13 root  root       4096 Jul 23 15:03 mysql-5.6.31-linux-glibc2.5-x86_64
-rw-rw-r--  1 user1 user1 314091873 Jul 23 12:40 mysql-5.6.31-linux-glibc2.5-x86_64.tar.gz

[root@rhel5 local]# cd mysql
[root@rhel5 mysql]# chown -R mysql .
[root@rhel5 mysql]# chgrp -R mysql .
[root@rhel5 mysql]#
[root@rhel5 mysql]#
[root@rhel5 mysql]# scripts/mysql_install_db --user=mysql --datadir=/usr/local/mysql/data


[root@rhel5 mysql]# chown -R root .
[root@rhel5 mysql]# chown -R mysql data
[root@rhel5 mysql]# bin/mysqld_safe --user=mysql --datadir=/usr/local/mysql/data/

[root@rhel5 mysql]#  cp support-files/mysql.server /etc/init.d/mysql
cp: overwrite `/etc/init.d/mysql'? y

[root@rhel5 mysql]#
[root@rhel5 mysql]# /etc/init.d/mysql stop
Shutting down MySQL..                                      [  OK  ]
[root@rhel5 mysql]# /etc/init.d/mysql start
Starting MySQL.                                            [  OK  ]

[root@rhel5 mysql]# ./bin/mysqladmin -u root password 'password'
Warning: Using a password on the command line interface can be insecure.

[root@rhel5 mysql]# mysql -u root -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 4
Server version: 5.6.31 MySQL Community Server (GPL)

mysql> exit
Bye
[root@rhel5 mysql]# cd

[root@rhel5 ~]# /etc/init.d/mysql restart
Shutting down MySQL..                                      [  OK  ]
Starting MySQL.                                            [  OK  ]

[root@rhel5 ~]# /usr/local/mysql/bin/mysql -u root -ppassword --execute="source data-for-upgrade07232016.sql" --force
Warning: Using a password on the command line interface can be insecure.

[root@rhel5 ~]#
[root@rhel5 ~]# cd /usr/local/mysql

[root@rhel5 mysql]# ll
total 128
[root@rhel5 mysql]# bin/mysql_upgrade -u root -p
Enter password:

[root@rhel5 mysql]#  bin/mysqladmin -u root -p shutdown
Enter password:

[root@rhel5 mysql]# bin/mysqld_safe --user=mysql --datadir=/usr/local/mysql/data


[root@rhel5 mysql]# mysql -u root -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.6.31 MySQL Community Server (GPL)

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| fms_test           |
| mysql              |
| performance_schema |
| test               |
+--------------------+
5 rows in set (0.05 sec)

mysql>
mysql>
mysql> exit
Bye

[root@rhel5 mysql]# mysql --version
mysql  Ver 14.14 Distrib 5.6.31, for linux-glibc2.5 (x86_64) using  EditLine wrapper

