# Problem Statement:
Create Hive Tables and Perform Queries.

## Procedure:

### Part 1: Based on petrol Data Set

**Run the Hive user interface using the following command.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%231/ICP%20%234/Documentation/10.jpg)

**Create the Table using following command**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%231/ICP%20%234/Documentation/11.JPG)

**Load the data using following command**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%231/ICP%20%234/Documentation/12.JPG)

**We use the following query for total amount of petrol in volume sold by every distributor. The total for all the volume sold is calculated based on distributor name.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%231/ICP%20%234/Documentation/13.JPG)

**In the next query we are displaying the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually. We are filtering out the top 10 distributors ID based on the vol_Out.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%231/ICP%20%234/Documentation/1.JPG)

**In the next query we are displaying real life 10 distributor name who sold petrol in the least amount.We are filtering out the top 10 distributors ID based on the vol_Out.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%231/ICP%20%234/Documentation/2.JPG)

**The constraint to this query is the difference between volume IN and volume Out is illegal in real life if greater than 500. As we see all distributors are receiving patrols on every next cycle.We are filtering out the Distributor ID based on the difference between Vol_IN and Vol_Out.**

![](https://github.com/VidyullathaKaza/BigData_Programming_Spring2020/blob/master/ICP/Module%20%231/ICP%20%234/Documentation/3.JPG)