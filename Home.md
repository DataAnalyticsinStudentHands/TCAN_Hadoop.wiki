## Pipeline for pollution data process

This document wants to provide all the necessary information for processing of the pollution data. 

![](https://github.com/DataAnalyticsinStudentHands/DASH-Documentation/blob/master/TCAN/img/workflow.png)

### 1. Hadoop “OneHourMP” package  
**Input**  
The program requires 3 arguments (in this order):  

* Input folder path (must contain input in csv format)
* Output folder path (output folder must not exist)
* Pollutant code(s) (as listed in Parameter ID column, see below). It is possible to list more than one code by writing them separated by comma (no spaces). Example: 42101,44201,88502.

The csv file included in the input folder contains the following columns (in this order):

* Year
* Month
* Day
* Hour
* Minute
* Region String
* Parameter ID (number)
* Name of parameter (unused in code)
* Site
* Cams (unused in code)
* Value
* Flag

**Output**

* `part-r-xxxxx` result file
* `_SUCCESS` file (ignore)

The content of the result file is organized in the <key, value> form, where:

* key = Parameter ID,Region,Site,Year,Month,Day,Hour
* value = one hour average

**To run**

In terminal, go to server folder containing the jar file "OneHourMP.jar", then insert the command:

`hadoop jar OneHourMP.jar OneHourMP.OneHourMPMain <hdfs input folder> <hdfs output folder - must not exist> <pollutant codes as 1,2,3...>`

**Notes on the code and possible improvements**
* The list of sites is retrieved from within the code while it is executed. The program is going to look in hdfs for the folder and file /gtoti/sites/sites.txt. To change sites list, simply substitute the text file with a new one. To run in a new environment, the code must be fixed to look for a new path.
* The output is set to have “,” as <key,value> separator. This way it is easier to convert to .csv.

### 2. Hadoop “Valid” package  
**Input**  
The program requires 2 arguments (in this order):  

* Input folder path (must contain input in csv format)
* Output folder path (output folder must not exist)

The csv file included in the input folder contains the following columns (in this order):

* Parameter ID (number)
* Region String
* Site 
* Year
* Month
* Day
* Hour
* Avg value

**Output**

* `part-r-xxxxx` result file
* `_SUCCESS` file (ignore)

The content of the result file is organized in the <key, value> form, where:

* key = Parameter ID,Region,Site,Year,Month,Day
* value = Hour,Value

**To run**

In terminal, go to server folder containing the jar file "ValidDay75.jar", then insert the command:

`hadoop jar ValidDay75.jar Valid.ValidMain <hdfs input folder> <hdfs output folder - must not exist>`

**Notes on the code and possible improvements**
* This code is designed to eliminate from the source file days with <75% of valid entries (less than 18 hours). The output file is identical in the form but it is ridden of these days.
* The package "Avg8" was already designed with this function, therefore this passage can be skipped. The output will be the same in either way. ValidDay75 MUST be used if only OneHourAvg is used before HourMax.

### 3.	Hadoop “Avg8” package  
**Input**  
The program requires 2 arguments (in this order):  

* Input folder path (must contain input in csv format)
* Output folder path (output folder must not exist)

The csv file included in the input folder contains the following columns (in this order):

* Parameter ID (number)
* Region String
* Site 
* Year
* Month
* Day
* Hour
* Avg value

**Output**  
* `part-r-xxxxx` result file
* `_SUCCESS file` (ignore)

The content of the result file is organized in the <key, value> form, where:

* key = Parameter ID,Region,Site,Year,Month,Day
* value = Beginning window hour,Avg Value

**To run**

In terminal, go to server folder containing the jar file "Avg8.jar", then insert the command:

`hadoop jar Avg8.jar Avg8.Avg8Main <hdfs input folder> <hdfs output folder - must not exist>`

**Notes on the code and possible improvements**

* The 8 hours rolling average is computed following, when possible, the EPA recommendations. A valid 8-hour average is one with at least 75% of the hourly data available. If there are only 6 or 7 hourly averages, divide by 6 or 7. If less than 75% data is available, substitute missing data with Minimum Detectable Level (we set MDL = 0.1). Refer to this link for more information and to this link for info about MDL (pg 134).
* To work, the input csv file must be sorted by date.
* There seems to be a bug where, despite the input rows being in chronological order in the csv file, they are occasionally read in the wrong order (typically this would cause the inversion of 2 adjacent rows). This causes a not significant, but visible, change in the average value.
* If a day in input has values for less than 8 hours, it will not be included in the output.

### 4.	Hadoop “HourMax” package  
**Input**  
The program requires 2 arguments (in this order):  

* Input folder path (must contain input in csv format)
* Output folder path (output folder must not exist)

The csv file included in the input folder contains the following columns (in this order):

* Parameter ID (number)
* Region String
* Site 
* Year
* Month
* Day
* Hour
* Avg value

**Output**  
* `part-r-xxxxx` result file
* `_SUCCESS file` (ignore)

The content of the result file is organized in the <key, value> form, where:

* key = Parameter ID,Region,Site,Year,Month,Day
* value = Max Hour,Max Value

**To run**

In terminal, go to server folder containing the jar file "HourMax.jar", then insert the command:

`hadoop jar HourMax.jar HourMax.HourMaxMain <hdfs input folder> <hdfs output folder - must not exist>`
