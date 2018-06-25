Welcome to Big Data Programming ICP 6 Wiki Page!!

Name: Vinay Santhosham
Class ID: 17

### Task 1: Use Sqoop to import and export mySQL Tables to HDFS

### 1. Creation of table in mySQL

Creation of table and insertion of data into table using following commands gives the resultant output shown in the screenshot

create table table name(column name1, column name 2);

insert into table name values(column1 value1, column2 value1);
![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/sql.PNG)
### 2. Import of SQL into HDFS through Scoop

Import of the table using following command and the respective screenshot is shown below.

sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table acad--m 1

![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/importing%20from%20sql.PNG)
![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/importing%20from%20sql1.PNG)
![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/imported%20into%20hdfs.PNG)
### 3. Export table from HDFS to mySQL.

Export of table from hdfs to mySQL using following command and the screenshots are shown below.

sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table acad --export -dir queryresult/part-m-0000

![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/exporting%20from%20hdfscommand.PNG)
![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/exported%20from%20hdfs%20to%20sql.PNG)
![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/exported%20into%20sql.PNG)

### Task 2: Create Hive Tables through HQL Script , Use Sqoop to export tables to Relational Databases

### 1. Creation of table in mySQL

Creation of table in mySQL as did in Part 1.
![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/table%20creation%20sql.PNG)

### 2. Export of table to mySQL through scoop
 Export of the table to mySQL from hive and the respective screenshots are shown below.

sqoopexport --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table empNew--export-dir/user/hive/warehouse/emp-m 1

![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/exporting%20from%20hive%20to%20sql.PNG)
![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/exporting%20from%20hive%20to%20sql1.PNG)
![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/exporting%20from%20hive%20to%20sql2.PNG)

### Task 3: Perform three queries from databases (Statistics, WordCount, Pattern Identifying)

### 1. Statistics

Statistics command is performed on the table stocks and the output is shown in the following screenshot.

![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/statistics.PNG)

### 2. WordCount

WordCount performed and the output is shown in the below diagram.

![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/wordcount.PNG)

### 3.Pattern Identification

Identifying of the specific pattern and the screenshot of the pattern is shown below.

![](https://github.com/vinaysanthosham/SparkInClass/blob/master/ICP/ICP6/patterns.PNG)