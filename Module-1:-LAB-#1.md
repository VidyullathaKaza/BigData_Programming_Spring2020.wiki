## OBJECTIVE:

* To understand and effectively implement map reduce functionality for finding common Facebook friends.
 
* Implement map reduce functionality and extract required results from YouTube dataset. 

* Hive - Store the input data from Kaggle into tables using hive commands and execute various queries on the dataset. 

* Solr - Upload the document into Solr and explore many ways of querying the data.

### PART-1:

**OBJECTIVE:** MapReduce functionality applied to find Facebook common friends.

**PROBLEM STATEMENT: **Facebook has a list of friends. When a person visits someone's profile, there may be a list of friends that person has in common with the profile being visited. Our goal is to find this list of common friends between two people. MapReduce can be used, so that everyone's common friends can be calculated once a day and those results can be stored for quick lookup.

Explanation:

Consider the following users: A, B, C, D, E

They have friends like this:

A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D

Using MapReduce, we have to figure out the mutual friends so that the output will be like:

[ A , B ] --> 	[C, D]
[ A , C ] --> 	[B, D]
[ A , D ] --> 	[B, C]
[ A , E ] --> 	[B, C, D]
[ B , C ] --> 	[A, D, E]
[ B , D ] --> 	[A, C, E]
[ B , E ] --> 	[C, D]
[ C , D ] --> 	[A, B, E]
[ C , E ] --> 	[B, D]
[ D , E ] --> 	[B, C]

**ALGORITHM**
The Map reduce diagram is as follows for the problem statement

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/MapReduceDiagram.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/1.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/2.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/3.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/4.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/5.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/6.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/7.png)



### PART-2:

### PART-3: