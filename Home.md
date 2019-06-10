### BIG DATA PROGRAMMING 
### IN CLASS PROGRAMMING 2

### NAME : RAJESHWARI CHOLLETI
### CLASS ID : 05
***
### `OBJECTIVE :PROGRAM TO CALCULATE WORDCOUNT, EVENODD, CHARACTER-COUNT USING THE CONCEPT OF MAP-REDUCE`
### MAP REDUCE

Map Reduce basically has a Mapper and a Reducer function. All the programs below use the same concept of Map Reduce. Mapper function divides the given Key-Value pair to intermediate Key-Value pair. It reads each line and splits the lines into tokens. Reducer function reduces them into smaller set of values. It gives the count in Key Value pairs. I have used 2 separate files, 1 for input and another for output. Same concept is used for all the the programs

### WordCount
In this program we are taking a set of words as input and calculating the Word Count of the words.It has two functions, one acts as Mapper to generate the Tokens and other as the Reducer for counting the words
Code snippets
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/icp2.2.PNG)
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/icp2.3.PNG)

### Output
Below are the input and output for the program respectively
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/icp2.4.PNG)
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/icp2.5.PNG)

### EvenOdd
In this program we are calculating the number of even and odd integers in the given set. We give a set of random numbers as the input to the program. 
Code Snippets
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/even.PNG)
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/even1.PNG)
Below are the input and output for the program respectively
### Output
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/even3.PNG)
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/even4.PNG)

### CharacterCount
In this program we calculate the character count given a set of random words. The difference with first program is that we get the individual character count here.
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/extra.PNG)
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/extra2.PNG)

### Output
Below are the input and output for the program respectively
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/extra3.PNG)
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/extra4.PNG)

### POM.xml
This is the Project Object Model.It has the details of the project and the configuration information for the Maven to build the project such as Dependencies, Build directory, Source directory etc.Maven uses this POM file to linking the dependencies and executing the goal.
![](https://github.com/RajeshwariCh/ICP2-BDP/blob/master/icp2.1.PNG)

### References
https://maven.apache.org/guides/introduction/introduction-to-the-pom.html
https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html