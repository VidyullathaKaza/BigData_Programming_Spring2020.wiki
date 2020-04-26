### Configurations/ steps followed:

**_1. Download first 3 packages in jar from below link._**

https://spark-packages.org/package/graphframes/graphframes

Now copy and paste it in your spark jar folder.

**_2.Run below command for Scala_**

Spark-shell -–packages graphframes:graphframes:0.6.0-spark2.3-s_2.11

**_3.Run below command for Pyspark_**

Pyspark --packages graphframes:graphframes:0.7.0-spark2.4-s_2.11

We can get the scala version when we run : spark-shell command

**_4. I updated my build.sbt file with scala version and graphframes_**

**_5. Loaded given data, created data frames and executed few commands:_**

## Task

**1. Import the data set as a csv file and create data frames directly on import than create graph out of the data frame created.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/1.PNG)

**2. Concatenate chunks into list & convert to DataFrame.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/2.PNG)

**3. Remove Duplicates.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/3.PNG)

**4. Create vertices, Name Columns and Output Dataframes.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/4.PNG)

**5. Vertex in-Degree and out-Degree.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/5.PNG)

**6. Apply the motif findings.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/6.PNG)

## Outputs:

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/r1.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/r2.PNG)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/r3.PNG)

### Bonus

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%235/Documentation/Screenshots/Bonus.PNG)

### My Learning Outcomes

In this ICP I learned a new concept "graph frames" in spark. Basic commands on creation of data frames.