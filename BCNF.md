A table is BCNF. When the table is in 3NF and For dependency like a-> B, A should be a super key which means A cannot be a non-prime attribute if B is a prime attribute.

To demonstrate this we create a table as given below

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/BCNF1.PNG)

Next we insert values into it 

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/BCNF2.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/BCNF3.PNG)

In the above table, one student can enroll in multiple subjects. A professor is assigned for each subject to the student. There can be multiple professors who can teach one subject. Here, StudentID and Subject form the primary key because by using StudentID and Subject we can able to find all the columns of the table. Also, the subject attribute depends on the professor’s name because one professor teaches only one subject but one subject may have two different professors. Therefore, the table is not in **BCNF** because here the subject is a prime attribute and the professor is a non-prime attribute.
To make this table satisfy **BCNF**, we can decompose this table into two different tables as follows

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/BCNF4.PNG)

Then we insert values into it

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/BCNF5.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/BCNF6.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/BCNF7.PNG)

Now the relation satisfies **BCNF**

