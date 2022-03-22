ON DELETE CASCADE clause in MySQL is used to automatically remove the matching records from the child table when we delete the rows from the parent table. To create this constraint we create the tables parent and child

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/cascade5.PNG) 

Once we created tables we insert values into it

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/cascade6.PNG) 

The inserted values as given below

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/Cascade1.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/Cascade2.PNG)

Once we delete the record in parent table(Band)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/cascade7.PNG)

Once we delete the record in parent table(Band) automatically it removes the matching records from the child table(Emp2)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/cascade3.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/Cascade4.PNG)

