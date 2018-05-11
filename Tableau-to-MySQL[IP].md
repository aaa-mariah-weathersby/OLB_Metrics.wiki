### Installing MySQL
Go to MySQL page to [download](https://dev.mysql.com/downloads/file/?id=476460) the correct instance


### Configuring MySQL
```
SHOW VARIABLES LIKE 'local_infile';
SET GLOBAL local_infile = 1;
```


### Creating MySQL DB/Tables
```
CREATE DATABASE OLB_Reports 
	DEFAULT CHARACTER SET utf8
	DEFAULT COLLATE utf8_general_ci;
```

`USE OLB_Reports;`

```
CREATE TABLE quotes1 (
	quote_id CHAR(20), 
	date_created CHAR(20),
	type CHAR(20)
);
```


```
CREATE TABLE quote_not_bind (
	quote_id CHAR(20), 
	rule_name CHAR(255)
);
```


LOAD DATA LOCAL INFILE '/Users/n903129/Desktop/quote1.txt' INTO TABLE quotes;

