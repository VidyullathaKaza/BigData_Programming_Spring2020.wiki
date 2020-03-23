## OBJECTIVE:

* To understand and effectively implement map reduce functionality for finding common Facebook friends.
 
* Implement map reduce functionality and extract required results from YouTube dataset. 

* Hive - Store the input data from Kaggle into tables using hive commands and execute various queries on the dataset. 

* Solr - Upload the document into Solr and explore many ways of querying the data.

### PART-1:

**OBJECTIVE:** MapReduce functionality applied to find Facebook common friends.

**PROBLEM STATEMENT: **Facebook has a list of friends. When a person visits someone's profile, there may be a list of friends that person has in common with the profile being visited. Our goal is to find this list of common friends between two people. MapReduce can be used, so that everyone's common friends can be calculated once a day and those results can be stored for quick lookup.

**ALGORITHM**

Explanation:

Consider the following users: A, B, C, D, E

They have friends like this:

A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D

Using MapReduce, we have to figure out the mutual friends so that the output will be like:

(1,2) (3,4) (1,3) (2,4) (1,4) (2,3) (2,3) (1,4,5) (2,4) (1,3,5) (2,5) (3,4) (3,4) (1,2,5) (3,5) (2,4) (4,5) (2,3)

### PART-2:

### PART-3: