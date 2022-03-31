In the second Normal form first the table must be in the first normal form and there should not be any partial dependency. If there are duplicate values in the row, they should be stored in their own separate tables and linked to the table using foreign keys. When a non-prime attribute is functionally dependent on a part of a candidate key, it is called partial dependency.
To demonstrate this first we create a table StudentProject as given below

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/2ndnorm1.PNG)

Next we insert values into it as given below

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/2ndnorm2.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/2ndnorm3.PNG)

In the above table, StudentID and ProjectNo are the primary key attributes. StudentName and ProjectName are the non-primary key attributes that should be functionally dependent on a part of the candidate key(ie partial dependency). To remove partial dependency decompose the table into separate tables as given below

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/2ndnorm4.PNG)

Next insert values into it

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/2ndnorm5.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/2ndnorm6.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/2ndnorm7.PNG)

Now the tables are not partially dependent and the tables are in second normal form


