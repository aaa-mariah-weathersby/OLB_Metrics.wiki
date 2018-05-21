### Installing MySQL
Go to MySQL page to [download](https://dev.mysql.com/downloads/file/?id=476460) the correct instance
>NOTE: During installation process, you must provide a Username and Password. Please save the Username and Password you
provided as you will need them later when connecting to Tableau.

### Configuring MySQL
In order to load external files into the database you must ensure the `local_infile` property is `ON`. To check if your version has `local_infile` enabled:
```
SHOW VARIABLES LIKE 'local_infile';
```

If variable is set to `OFF`:
```
SET GLOBAL local_infile = 1;
```

> Alternatively, you can run insert statements if the above is not working.

### Creating MySQL DB/Tables
1. Create a database in your MySQL instance:
> NOTE: In order for Tableau to be able to process the injected data you must declare the `DEFAULT CHARACTER SET` to `utf8

```
CREATE DATABASE OLB_Reports 
	DEFAULT CHARACTER SET utf8
	DEFAULT COLLATE utf8_general_ci;
```

2. Switch over to created database:

```
USE OLB_Reports;
```

3. Create a new table called `quotes` for storage of all quote objects with given schema:
```
CREATE TABLE quotes (
    quote_id CHAR(20), 
    date_created CHAR(20),
    type CHAR(20),
    premium_offered CHAR(1)
);
```
   * Associated quotes.txt file needs to adhere to following schema with a tab delimiter:
```quote_id date_created type```

4. Create a new table called `quote_not_bind` for storage of all QNB quote objects with :
```
CREATE TABLE quote_not_bind (
	quote_id CHAR(20), 
	rule_name CHAR(255)
);
```
   * Associated quote_not_bind.txt file needs to adhere to following schema with a tab delimiter:
```quote_id rule_names```
> NOTE: lists of multiple rule_names are space delimited

### Manual SQL Statements

#### Sample Inserts

```
insert into quotes values ('9012345', '03-04-2018', 'QuoteNotBind', '0');
insert into quote_not_bind values ('9012345', 'VSR > 27');
```

#### Tableau consolidate view of data to render all reports
```
select q.quote_id, date_created, type, premium_offered, rule_name from quotes q left join quote_not_bind qnb on q.quote_id = qnb.quote_id
```

### Connecting MySQL to Tableau

#### Load 

File > Import Workbook

Select the (Quotes2.twb)[https://github.com/aaa-mariah-weathersby/OLB_Metrics/blob/parser_v2/tableau/Quotes2.twb].

> NOTE : This file should also be on the master branch.

#### First Time Manual Connection

1. Launch Tableau and navigate to the "connect" menu on the upper left hand corner.

2. Select "MySQL". Configure MySQL connection as follows:
```
Server: localhost
Port: 3306
Username: username you provided when installing MySQL
Password: password you provided when installing MySQL
```
3. Select Sign In.

4. Select "Database" dropdown on the left hand panel and select the database you want to connect to.
>NOTE: Once you select your database, a list of the tables will appear on the left hand panel

5. Drag the table of your choice to the "drag here" panel and click "update now".
>NOTE: Before updating, you should see your columns with no data filled in. After updating, your columns should be populated with data. 

