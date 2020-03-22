aktualizace systemu
-------------------
equo update 
equo upgrade


aktualizace portage
--------------------
emaint -a sync
!emerge --oneshot portage

vymazani stare mysql
---------------------
emerge -C dev-db/mysql
rm -rf /var/lib/mysql
rm -rf /var/log/mysql
rm -rf /usr/share/mysql
rm -rf /etc/mysql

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