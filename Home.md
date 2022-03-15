Welcome to the Database-105 wiki!

Initially we create two tables Emp2 which contains details about the employees and band table which contains the details about the work level of employees. the Emp2 table refer the band table via foreign key(ie band_id).


![](https://github.com/vijay4565/Database-105/blob/main/wiki_pages/Capture2.PNG)

Next we inserted the details into the two tables

![](https://github.com/vijay4565/Database-105/blob/main/wiki_pages/Capture3.PNG)

Next we add the NOT NULL constraint to the foreign key column and it shows the following error

![](https://github.com/vijay4565/Database-105/blob/main/wiki_pages/Capture5.PNG)

since in the foreign key column one of the value contains NULL it doesn't accepts NOT NULL constraint

![](https://github.com/vijay4565/Database-105/blob/main/wiki_pages/Capture7.PNG)

once we delete the row containing null value then we can add the NOT NULL constraint to existing foreign key

![](https://github.com/vijay4565/Database-105/blob/main/wiki_pages/Capture8.PNG)

we can add NOT NULL constraint in the following way

![](https://github.com/vijay4565/Database-105/blob/main/wiki_pages/Capture9.PNG)