aktualizace systemu
-------------------
1. equo update
2. equo upgrade


aktualizace portage
--------------------
1. emaint -a sync

vymazani stare mysql
---------------------
1. emerge -C dev-db/mysql
2. rm -rf /var/lib/mysql
3. rm -rf /var/log/mysql
4. rm -rf /usr/share/mysql
5. rm -rf /etc/mysql

instalace
---------

1. emerge --ask dev-db/mysql
2. chmod -R 0777 /var/lib/mysql
3. emerge --config =dev-db/mysql-8.0.19-r1
  choose password - mysql_native_password
4. chmod -R 0777 /var/log/mysql
5. systemctl enable mysqld
6. systemctl start mysqld


gemy
-----
vymazat gemfile.lock

open console mysql v RM
"create database databook_development"