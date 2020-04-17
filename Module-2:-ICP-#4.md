# Spark Streaming and Data Analysis

Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. Data can be ingested from many sources like Kafka, Flume, Kinesis, or TCP sockets, and can be processed using complex algorithms expressed with high-level functions like map, reduce, join and window. Finally, processed data can be pushed out to filesystems, databases, and live dashboards.

## Part 1 : Spark Streaming using Log File Generator

Write the text files into log directory subsequently getting streamed by the other process.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/1.png)

code to generate the log file creation. There will be 5 seconds delay between creation of files.

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/2.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/3.png)

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/4.png)

### Input : The input is given in console using netstat on port 9999

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/12.png)

### Output : We can see the word count

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/5.png)

## Part 2 : Spark Streaming for TCP Socket: Code for listening using TCP socket the words and the word count logic is implemented

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/6.png)

## Input : The input is given in console using netstat in TCP port 9999

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/11.png)

## Output : The output shows that the input words are streamed from console and is counted

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/10.png)

## Bonus : Spark Streaming for Character Frequency using TCP Socket.

### Code

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/7.png)

### Input : The input is given in console using netstat in TCP port 9999

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/9.png)

### Output : The output shows that the input words are streamed from console and is counted

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%232/ICP%20%234/Documentation/ScreenShots/8.png)
