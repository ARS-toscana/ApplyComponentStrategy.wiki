In this section an example of the use of **ApplyComponentStrategy** function is proposed. 

The function receives as input a dataset containing information about the number of positives that have been detected by different algorithms and returns as output the component analysis.


***

## Input:
As reported in [Structure of input data](https://github.com/ARS-toscana/ApplyComponentStrategy/wiki/Structure-of-input-data), the inputs can be different. The function can be powered by a table in wich each row corresponds to one individual, or by a table in wich each row corresponds to one or more "sets of the algorithms". 

An example is provided:

### Individual Level Input
| emergency_room_diagnosis | hospitalisation_primary | hospitalisation_secondary | 
|-------------------|-------------------|---------------------|
| 0                 | 0                 | 0                   | 
| 1                 | 0                 | 0                   | 
| 1                 | 0                 | 0                   | 
| 1                 | 0                 | 0                   | 
| 1                 | 0                 | 0                   |
| 1                 | 1                 | 0                   | 
| 0                 | 1                 | 0                   | 
| 1                 | 1                 | 0                   | 
| 1                 | 1                 | 0                   | 
| 1                 | 1                 | 0                   |
| 0                 | 1                 | 1                   | 
| 1                 | 1                 | 1                   |
| 1                 | 1                 | 1                   | 
| 1                 | 1                 | 1                   |
| ...               |                   |                     |

In an individual-level input dataset the **unit of observation** is an individual, the value **1** is placed at the algorithm(s) that has identified the subject as positive.

### Non-individual Level Input
| emergency_room_diagnosis | hospitalisation_primary | hospitalisation_secondary | N      |
|--------------------------|-------------------------|---------------------------|--------|
| 0                        | 0                       | 0                         | 270539 |
| 1                        | 0                       | 0                         | 245    |
| 1                        | 1                       | 0                         | 78     |
| 0                        | 1                       | 0                         | 55     |
| 0                        | 0                       | 1                         | 220    |
| 1                        | 1                       | 1                         | 25     |
| 1                        | 0                       | 1                         | 32     |
| 0                        | 1                       | 1                         | 19     |


In an non-individual-level input dataset the **unit of observation** are the algorithms and all the possible intersections between them. Let's proceed by example:


The second row has the value **1** placed only at **emergency_room_diagnosis**, so the value **245**, that is present in column N, corresponds to the number of individuals classified as positive ONLY by the algorithm **emergency_room_diagnosis**. **55** in the fourth line corresponds instead to individuals detected ONLY by **hospitalisation_primary** . The third row corresponds to the individuals detected by the intersection **emergency_room_diagnosis** and **hospitalisation_primary**, and so on.

It might be useful to see the data represented in a Venn diagram, as in the following figure:

<img src="https://github.com/ARS-toscana/ApplyComponentStrategy/blob/composites_to_be_compared/Apply_example/venn_diagramm2.png" width="500" height="500">


Therefore algorithm **Narrow, meaning H** is decomposed into 4 different rows of the dataset, and the total number of persons detected by **Narrow, meaning H** will be equal to:
133 + 111 + 124 + 132.

***

## Component, composite, and composite to be compared:

The function requires 3 main parameters: **Component**, **composite**, and **composite_to_be_compared**.
* The **Component** , are the starting algorithms, so in the example they would be : **Narrow, meaning H**, **Narrow, meaning P** and **Possible, meaning H**. 

* The **composite** are instead pairs of algorithms that we want to compare. 
If for example we define the list (**Narrow, meaning H**,  **Narrow, meaning P** ) as composite, the function would return the component analysis, returning the number and the proportion of individuals that are detected in **Narrow, meaning H**, in **Narrow, meaning P** and in their intersection. 

* The  **composite_to_be_compared**, on the other hand, are algorithms that are considered together, but of which the function does not return a component analysis. 
If for example we define the list (**Narrow, meaning H**,  **Narrow, meaning P** ) as composite_to_be_compared, a new algorithm will be created and it will be considered similar to a component, that could be named "All Narrow".


***

## Output:

The function returns as output a new table showing the component analysis, and a figure is provided to aid interpretation. 

Continuing our example, we can define the three main parameters in this form:

*  Component: **Narrow, meaning H**,  **Narrow, meaning P**,  **Possible, meaning H**

* composite_to_be_compared: **All Narrow**, composed by "Narrow, meaning H" and  "Narrow, meaning P"

* composite : **All Narrow vs Possible, meaning H**


The funtion will return the following figure:

<img src="https://github.com/ARS-toscana/ApplyComponentStrategy/blob/composites_to_be_compared/Apply_example/g_figure/figure.PNG" width="1000" height="500">

and to complete the analysis, the following table will also be provided:

| ord_alg                              | N_00 | N_  | N_pop | N_01 | N_10 | N_11 | ord_algA | ord_algB | PROP_ | PROP_10 | PROP_11 | PROP_01 |
|--------------------------------------|------|-----|-------|------|------|------|----------|----------|-------|---------|---------|---------|
| 1: Narrow, meaning H                 | 1881 | 500 | 2381  | 0    | 0    | 0    | -        | -        | 21,00 | 0       | 0       | 0       |
| 2: Narrow, meaning P                 | 1881 | 500 | 2381  | 0    | 0    | 0    | -        | -        | 21,00 | 0       | 0       | 0       |
| 3: Possible, meaning H               | 1881 | 500 | 2381  | 0    | 0    | 0    | -        | -        | 21,00 | 0       | 0       | 0       |
| 4: All Narrow                        | 1637 | 744 | 2381  | 0    | 0    | 0    | -        | -        | 31,25 | 0       | 0       | 0       |
| 5: All Narrow VS Possible, meaning H | 1500 | 881 | 2381  | 137  | 381  | 363  | 4        | 3        | 37,00 | 16      | 15      | 6       |

<br>
Where:
<ul>
<li> <b>N</b> correspond the the number of people classified as positive</li>
<li> <b>PROP</b> correspond to the proportion of people classified as positive</li>
<li> <b>ord_alg</b> correspond to the order of the algorithm </li>
</ul>
<br>
Subscripts have the following meaning:
<ul>
<li> <b>_00</b> : not detected by any algorithm</li>
<li> <b>_10</b> : detected by the right-hand component</li>
<li> <b>_01</b> : detected by the left-hand component</li>
</ul>