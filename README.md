# SQL-notes
-

## Basics
-

### how to create a table !
-

```mysql
create table <table name> (<columns...>)
```

#### example

```mysql
create table emp (
eid int primary key,
ename varchar(20) not null,
eage int,
eaddr varchar(20) default 'cairo',
hiredate date default (current_date()),
Dnum int
);
```
***notes***:
	* you mark a column as a primary key by adding "primary key" after the def.
	* you have to wrap any expression with parenthesis like current_date().
	* you can mark a column by not null to prevent it to have null values.
	* you can make columns have default values incase it didn't get a value.


### How to Insert entries into a table
-
Inserting into tables will create a new entry for the table.
You have to initialize all columns unless they have default values or they can have NULL values.


```mysql
-- insert
insert into emp
values (1, 'ali', NULL, 'alex', '2011/1/1', NULL);

```
here you inserted a whole entry with all columns [some of them can have NULL]

---
```mysql
-- insert specific columns only
insert into emp(ename, eid)
values ('eman', 2);

```
here you specified specific columns to insert (the other must either have default or can be NULL)

---
```mysql
-- insert constructor
-- this inserts more than one row. combined with specifying colums
insert into emp(ename, eid)
values ('eman', 8), ('ali', 12), ('nada', 7);
```
here is something called insert constructor, where you can insert more than one entry.
and at the same time you can specify columns to be entered.

---

### Updating a table
-
this lets you update columns of either the whole table or certain entries using "where" keyword

---
```mysql
-- update
-- updates specific rows using the 'where' keyword
update emp
set ename='omar', eage=22
where eid = 1;
```
here you updated rows ename and eage at the entry where eid is 1.

---

```mysql
-- updates all the table (without 'where' keyword)
-- this will increase all table's eage by one
update emp
set eage = eage + 1;
```
here you updated eage column for the whole table...

---
```mysql
-- NULLs all column from the whole table
update emp
set eage=NULL;
```
again, you can update the whole table's columns
here you updated the eage column to be NULL.

---

### Alter !!

with alter you can alter the tables columns

```mysql
-- you "alter" the table by "add"ing new column
alter table emp add sal int

-- you "alter" the table by "modify"ing an already existing column
alter table emp modify COLUMN sal bigint

-- you "alter" the table by "drop"ing a whole column
alter table emp drop column sal
```
self explanatory..

---

### Select !

this lets you select columns from tables to extract it to you

```mysql
-- the start "*" refers to all columns
select * from emp;
```
this will get you the whole table..

---

```mysql
-- specifying column/s
select eage from emp;
```
here you specified that you want eage column from emp table.

---

```mysql
select eage, ename from emp;
```
here you selected two columns (eage, ename) from emp.

---

```mysql
-- using "where"
select eid from emp
where eid > 2;
```
here you wanted to get specific entries from a spcific column

---

***note***:
	* using select does not change anything in the database, whether it's data or metadata


```mysql
-- you don't do arithmetic operation like >, <, ==, with NULL.
-- instead you use "is not" and "is"
-- disctict will remove duplicate combination of ename and eage...
select distinct ename, eage from emp
where eage is not NULL;
```
---

```mysql
select *
from emp
where eage=21;

select *
from emp
where eage = 21 or eage = 23;

select *
from emp
where eadd = 'alex';


SELECT *
from emp
where eage between 20 and 40;

-- equavalent to ..
SELECT *
from emp
where eage >= 20 and eage <= 40;
```
other more examples...

