## OBJECTIVE:

* To understand and effectively implement map reduce functionality for finding common Facebook friends.
 
* Implement map reduce functionality and extract required results from YouTube dataset. 

* Hive - Store the input data from Kaggle into tables using hive commands and execute various queries on the dataset. 

* Solr - Upload the document into Solr and explore many ways of querying the data.

### PART-1:

**MapReduce functionality applied to find Facebook common friends.**

**PROBLEM STATEMENT:** Facebook has a list of friends. When a person visits someone's profile, there may be a list of friends that person has in common with the profile being visited. Our goal is to find this list of common friends between two people. MapReduce can be used, so that everyone's common friends can be calculated once a day and those results can be stored for quick lookup.

**Explanation:**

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
The Map Reduce Diagram is as follows for the problem statement

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/MapReduceDiagram.png)

1)The input from the data is listed for each friends (ex: A->B,C,D). This input is extracted and node to node connection is shown in the input data file such (AB,AC,AD) 

2)The mapper reads this from the text data file row by row and input is split in the splitter phase. 

3)The node to node connection list is sent from mapper to reducer as (AB,AC,AD..etc). This is the key and this information is added into a HashMap where for each node, the list of connected nodes are added into the hash map HashMap<String,List>. ex: A->B,C,D B->A,C,D,E C->A,D,C,E . .

4)In the reduce phase, each node along with every other node is checked to find common nodes between them, using a util retainall function on HashSet ex: A->B,C,D B->A,C,D,E = (A,B) = (C,D) . . . .

5)This list of common friends between each node is shuffled and sorted and pushed to context, from where it is written to output file.

The MapReduce java program **CommonFriends.java** is as follows.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/1.png)

The input file **Friends.txt** is pushed into HDFS using following commands

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/2.png)

**The Maven clean install is performed in the project directory. After the successful install, the jar file is created in the target directory**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/3.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/4.png)

This jar file executable is run on the input file to get the output. The format of the command is as follows **hadoop jar 'jarfile name along with location' 'Classname to run' 'inputfilepath' 'outputfilepath'**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/5.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/6.png)

The output directory can be seen in HDFS file system. For each pair of friends, common friends are listed. **Output.txt**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q1/7.png)

### PART-2:

**PROBLEM STATEMENT:** Map reduce functionality applied to analyze YouTube dataset.

The java code **YoutubeVideos.java **and the below image shows the code for finding out what are the top 5 categories with maximum number of videos uploaded.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/1.png)

The Maven clean install is performed in the project directory. After the successful install, the jar file is created in the target directory

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/2.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/3.png)

This jar file executable is run on the input file to get the output. The format of the command is as follows** hadoop jar 'jarfile name along with location' 'Classname to run' 'inputfilepath' 'outputfilepath'**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/4.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/5.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/6.png)

The input data file **Sample_Youtube_DataSet.txt** is as follows. The data file has been cleaned. Few columns which were too large and of no use such as related video IDs are removed. The file columns are re-arranged as video ID, category , rating and so on..

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/7.png)

The output file HDFS is generated after the jar file has been run with input file. Shows the count of all the categories and their count

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/8.png)

The data from the output file is taken and sort command is applied on it and first 5 records are printed. This shows the required output for the question

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/9.png)

The java file for finding out the top 10 rated videos on YouTube is as follows. **YoutubeVideosRatings.java**. The jar is run after maven installation.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/10.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/11.png)

The output HDFS file shows all the aggregate ratings for all the videos in the file.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/12.png)

The output is sorted and top 10 is printed as follows. **YouTubeTop10Ratings**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q2/13.png)

### PART-3:
## HIVE

We login to Hive and create database, under which tables can be created. Use database command is used to specify hive to use the database name specified.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/1.png)

Create table Zomato with all the columns from the input data file. The complex data types struct is used for Cuisines, array string for locality and map of string, string for currency. The usage and querying of the data from these complex data fields are shown below. The delimiter '$' in the last row of table creation says, the collections such as arrays, struct are separated by $. And maps keys terminated by ':' says, the map key value pairs are separated.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/2.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/3.png)

The data file is loaded onto the table

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/4.png)

The input **zomato.csv** file is as follows.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/5.png)

After the data has been loaded onto the table, the following queries can be applied

**Query1:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq1.png)

**Query2:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq2.png)

**Query3:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq3.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq3a.png)

**Query4:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq4.png)

**Query5:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq5.png)

**Query6:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq6a.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq6b.png)

**Query7:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq7.png)

**Query8:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq8.png)

**Query9:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq9a.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq9b.png)

**Query10:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq10.png)

**Query11:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq11.png)

**Query12:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/hq12.png)

## Solr

The document using Solr for indexing and then queried.

The Solr new instance directory is created, and a collection named Zomato is created. In that collection we upload a document which is indexed by Solr Lucene.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/s1.png)

The **Schema.xml** shows the various column ids and the unique Ids that the document contains.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/s2.png)

The data is updated using update request handler.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/s3a.png)

Once the document column ids and the schema.xml file are compatible, the data gets uploaded and indexed. The success message shows this.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/s3b.png)

The following are the queries executed using select request handler in the query window.

**Query1:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq1.png)

**Query2:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq2.png)

**Query3:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq3.png)

**Query4:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq4.png)

**Query5:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq5.png)

**Query6:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq6.png)

**Query7:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq7.png)

**Query8:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq8.png)

**Query9:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq9.png)

**Query10:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq10.png)

**Query11:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq11.png)

**Query12:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-1/Documentation/Q3/sq12.png)

**References:**

* https://acadgild.com/blog/hive-complex-data-types-with-examples
* https://acadgild.com/blog/hive-beginners-guide
