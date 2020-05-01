## **PART-1:** Find Facebook mutual friends using Map reduce on Spark.

### Algorithm Implementation:

### Map and reduce functions:

### Map function:

Generates key value pairs.

Person and each friend iterates over the key in sorted manner.

Remaining friends are present in the value.

### Reduce function:

Grouping of keys is done before reduce task.

Intersection of same keys is done and final result is obtained.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/1.%20Facebook%20Mutual%20Friends/2.JPG)

### Demo Input:

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/1.%20Facebook%20Mutual%20Friends/3.JPG)

### Demo Output:

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/1.%20Facebook%20Mutual%20Friends/4.JPG)

### Dataset Input:

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/1.%20Facebook%20Mutual%20Friends/5.JPG)

### Dataset Output:

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/1.%20Facebook%20Mutual%20Friends/6.JPG)

Spark code runs more faster than Hadoop Map-reduce code due to in-memory computation.

## Part-2: Spark Dataframes

FIFA dataset is used to implement this.

**a.**

**Dataframe is created by loading dataset with schema containing various struct types.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/1.JPG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/2.JPG)

**b.**

### Queries:

**1. Number of teams in various stages**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/31.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/3.JPG)

**2. Goals scored in range of [2,5] by home teams**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/41.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/4.JPG)

**3. Finding attendance for current day and maximum attendance of that stadium**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/51.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/5.JPG)

**4. Left outer join**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/61.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/6.JPG)

**5. Pattern matching: playing in finals and homeTeamInitials like 'ITA'**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/71.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/7.JPG)

**6. Average goals scored by each team**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/81.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/8.JPG)

**7. Performing UNIONALL and displaying row count**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/91.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/9.JPG)

**8. FULL JOIN**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/101.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/10.JPG)

**9. Number of times, when a country scored more than 6 goals.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/111.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/11.JPG)

**10. Goals scored by countries in particular period**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/121.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/12.JPG)

**11. Total goals scored by each country**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/131.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/10%20queries/13.JPG)

**c.**

**Queries on Spark RDD's and Spark DataFrame's**

RDD is created and displayed.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/1.JPG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/2.JPG)

DataFrame is created from RDD by specifying the underlying schema.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/3.JPG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/4.JPG)

**1. Displaying total goals by each nation in descending order**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/5.JPG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/6.JPG)

**2. Displaying the years in which host wins**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/7.JPG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/8.JPG)

**3. Selecting winners for the years ending with 8**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/9.JPG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/10.JPG)

**4. Displaying the row for a particular year.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/11.JPG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/12.JPG)

**5. Selecting countries who have played more matches**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/13.JPG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/2.%20Spark%20Dataframes/Queries%20on%20RDD%20and%20DataFrame/14.JPG)

### Comparison of results:

Output is same for both RDD and DataFrames.

For RDD, Schema should be supplied explicitly, where as data frame implicitly extracts the schema from the given data.

For grouping, RDDs are slow and Data frames runs faster.

RDDs works best for low level actions and transformations.

Dataframes are more suited for data with high abstraction.

RDDs can be used for unstructured data, while Dataframes can only be used for structured and semi structured data.

## Part-3: Perform word count on Twitter streaming data

To use Twitter Streaming API, developer account is required which provides the credentials to download real time streaming data.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/3%20%20Twitter%20Streaming%2C%20Word%20Count/1.JPG)

Credentials are passed as arguments.

Stream is created and data is filtered.

Filtered data is divided into words and word count is obtained using Map-reduce algorithm.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/3%20%20Twitter%20Streaming%2C%20Word%20Count/2.JPG)

**Output:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/3%20%20Twitter%20Streaming%2C%20Word%20Count/3.JPG)

**Part-4: Spark GraphX**

Wordgame dataset is used for this.

**Input:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/11.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/1.JPG)

### a. Pagerank: Used to find influential vertices and edges in a graph.

Dataset is loaded and vertices and edges are identified.

**Word1 is taken as vertex. **Both word1 and word2 can also be considered as vertices, but due to time constraint, vertices are confined to word1 only.

**Edge is taken as path from word1 as source and word2 as destination.** We are considering only unidirectional edges.

Similarly bidirectional edges can also be considered as edges where source is word2 and destination becomes word1.

**Graph frame is created based on vertices and edges.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/2.JPG)

**Schema and vertices output:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/3.JPG)

**Edges output:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/41.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/4.JPG)

Pagerank is calculated for the graph frame constructed above.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/51.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/5.JPG)

**Page rank output:**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/61.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/Labs/Lab-2/Documentation/4%20%20Graph%20Page%20Rank/6.JPG)

## b. Importance of using Graphx

GraphX is Spark API to implement parallel and iterative graph processing.

It extends Spark RDD to generate a multi-directed graph containing vertices and edges associated with them.

It has several algorithms like Page rank, connected components, triangle count etc for processing the graphs efficiently.

Graph frame is constructed from vertices and edges. Here due to time factor, uni-directed graph is used.

GraphX can also be used to perform computations and implement algorithms on multi-directional graphs as well.

Page rank algorithm is implemented on that graph frame.

GraphX efficiency is comparable with the fast graph systems while preserving the Spark core features like fault tolerance, in-memory computation and flexibility.

## References:

https://developer.twitter.com

https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv

https://data-flair.training/blogs/apache-spark-rdd-vs-dataframe-vs-dataset/

https://spark.apache.org/docs/latest/graphx-programming-guide.html#pagerank

https://www.toptal.com/apache/apache-spark-streaming-twitter

https://www.programcreek.com/scala/org.apache.spark.streaming.twitter.TwitterUtils

https://www.kaggle.com/anneloes/wordgame

https://www.edureka.co/community/12000/what-the-difference-between-rdd-and-dataframes-apache-spark