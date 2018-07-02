**NAME: HARISH CHANDRA JYOSHI**

**CLASS ID: 06**

**TEAM ID: 04**

**UMKC EMAIL ID: hjddh@mail.umkc.edu**

**NAME: ATLURI VENKATA AKHILA KRISHNA**

**CLASS ID: 01**

**TEAM ID: 04**

**UMKC EMAIL ID: vagq2@mail.umkc.edu**

**Video link:** https://youtu.be/C78Zng8V08s

# **TASK 1:**

**OBJECTIVE**
1.**HIVE USECASE**

a)Create a Hive Table including Complex Data Types

b)Use built-in functions in your queries

c)Perform   10   intuitive   questions   in   Database

**DATASET used:** I have used superheroes as my dataset

**Queries:**
 I have created a hive table for superheroes dataset with array data type for haircolor and eye_color column.

 I performed the following queries.

**SUPER_HERO TABLE:**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/table.png)

**Query1:**

**Wordcount:** Counting number of words in the Race column.

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/wordcount.png)

**Query2:**

**Sum of Weights grouped by Publisher:** Calculating sum of the weights grouped by publisher column.

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/sum%20%20o%20fweigjts%20grouped%20by%20publisher.png)

**Query3:**

**A substring of 1 t0 4 characters:** Generating a substring from the publisher column **(built-in function)**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/substrinhg.png)

**Query4:**

**Pattern Matching**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/pattern%20matching.png)

**Query5:**

**Counting whose height is greater than 165**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/height165.png)

**Query6:**

**Counting different types of eye colors and grouping by eye color**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/groupby%20and%20count.png)

**Query7:**
 
**To get distinct Skin colors in the superhero dataset**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/distinct%20skin%20color.png)

**Query8:**

**Retrieving average Height in the Dataset** **(Aggregate function)**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/average%20height.png)

**Query9:**

**To get Name and Concatenating Skin color and height** **(built-in function)**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/concatenate.png)

**Query 10:**

**Counting Different types of alignment in data set.** **(built-in function)**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Hive/count%20alignment.png)

# **TASK 2:**

**SOLR USECASE**

a.Create a Solr Collection including our own Field Types

b.Perform  10  intuitive  questions  in  Dataset .

Dataset used: I have used superheroes as my data set 

**Queries:**

I have performed a various different type of queries. created an instancedir and Solr collection and edited the schema and included various field types.

**Generated and cretaed a instace dir**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/creating%20collection.png)

**Edited schema and include field types**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/Solr%20feilds.png)

**Uploaded document into solr cloud**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/docmemt%20uploaded%20into%20SOLR.png)


**Query1:** To get the weight between a certain range

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/weight%20range.png)

**Query2:** To get a specific column from the dataset

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/solr%20q1%20gender%2Cspecific%20coloumns.png)

**Query3:** proximity search which searches for a word within a specific range.

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/proximity.png)

**Query4:** fuzzy search which searches for a term similar to a specified term.
![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/fuzzy.png)

**Query5:** Facet search categorizes the documents in the index.

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/facet.png)

**Nested_Query1:** To get alignment and eye_color using **AND** operator

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/And%20nested%20query1.png)

**Nested_Query2:** Using **AND** and **NOT** operator

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/AND%20and%20NOT%20nested%20quey%202.png)

**Nested_Query3:**  Using **range** and **AND** operator

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/range%2C-%2Cand%20nested%20query3.png)

**Nested_query4:** Using **OR** and **AND** operator.

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/OR%20and%20AND%20query4.png)

**Nested_query5:** using **AND**, **range**, **NOT** operator.

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/lab2/Documentation/Solr/And%2Crange%2Cnot%20nested%20query%205.png)

**# References:**

1.https://www.tutorialspoint.com/apache_solr/apache_solr_querying_data.htm
2.https://community.modeanalytics.com/sql/tutorial/sql-subqueries/
3.https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html
4.https://acadgild.com/blog/working-with-hive-complex-data-types
5.https://www.kaggle.com/claudiodavi/superhero-set/data










