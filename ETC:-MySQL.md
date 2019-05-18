## installation message
  
We've installed your MySQL database without a root password. To secure it run:  
> mysql_secure_installation  
  
MySQL is configured to only allow connections from localhost by default  
  
To connect run:  
> mysql -uroot  
  
To have launchd start mysql now and restart at login:  
> brew services start mysql  
  
Or, if you don't want/need a background service you can just run:  
  
> mysql.server start  

## User

> mysql -u root -p  
> create user '사용자'@'localhost' identified by '비밀번호';  
> grant all privileges on *.* to '사용자'@'localhost';  
> grant all privileges on DB이름.* to '사용자'@'localhost';  
> drop user '사용자'@'localhost';  
  
## Database  
  
> create database cache_python_memcached;  
> drop database  
  
## Table

`CREATE TABLE IF NOT EXISTS tasks (`  
`    task_id INT AUTO_INCREMENT,`  
`    title VARCHAR(255) NOT NULL,`  
`    start_date DATE,`  
`    due_date DATE,`  
`    status TINYINT NOT NULL,`  
`    priority TINYINT NOT NULL,`  
`    description TEXT,`  
`    PRIMARY KEY (task_id)`  
`)  ENGINE=INNODB;`  
  
  