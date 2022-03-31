In the third normal form, the table is in the third normal form, if it is in the second normal form. Every non-key column must be mutually independent. Identify any columns in the table that are interdependent and break those columns into their own separate tables. There should not be any transitive dependency for non-prime attributes.
When there is a relationship exists between the primary key and non-key attribute within a table it is called functional dependency. When there is an indirect functional dependency between the attributes it is called Transitive Dependency. If A -> B and B -> C then A -> C is called Transitive Dependency. To achieve Third Normal Form (3NF) we have to eliminate Functional Dependency.

To demonstrate this first we create table as given below

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/3rdnorm1.PNG)

Next we insert values into it

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/3rdnorm3.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/3rdnorm2.PNG)

In this table, MovieID->ListingID and ListingID->ListingType are the attributes which have transitive functional dependency. Therefore, MovieID -> ListingType has transitive functional dependency.

To remove Transitive Dependency, we can split the tables as given below

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/3rdnorm4.PNG)

Next we insert values into it

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/3rdnorm5.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/3rdnorm6.PNG)

![](https://github.com/vijay4565/Database-105/blob/main/wiki_images2/3rdnorm7.PNG)

Now the tables are not transitive dependent and they are in third normal form(3NF)



