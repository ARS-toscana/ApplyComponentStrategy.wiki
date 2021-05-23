In this section an example of the use of **ApplyComponentStrategy** function is proposed. 

The function receives as input a dataset containing information about the number of positives that have been detected by different algorithms and returns as output the component analysis.


***

## Input:
As reported in [Structure of input data](https://github.com/ARS-toscana/ApplyComponentStrategy/wiki/Structure-of-input-data), the inputs can be different. The function can be powered by a dataset in which each row corresponds to one individual, or by a datasetin which each row corresponds to one or more combination of algorithms, observed with their occurrences. 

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


In an non-individual-level input dataset the **unit of observation** are the combination of algorithms. Let's proceed by example:


The second row has the value **1** placed only at **emergency_room_diagnosis**, so the value **245**, that is present in column N, corresponds to the number of individuals classified as positive ONLY by the algorithm **emergency_room_diagnosis**. **55** in the fourth line corresponds instead to individuals detected ONLY by **hospitalisation_primary**. The third row corresponds to individuals detected by both **emergency_room_diagnosis** and **hospitalisation_primary**, and so on.

It might be useful to see the data represented in a Venn diagram, as in the following figure:

<img src="https://github.com/ARS-toscana/ApplyComponentStrategy/blob/Example/venn_diagramm2.png" width="500" height="500">


Therefore algorithm **emergency_room_diagnosis** is decomposed into 4 different rows of the dataset, and the total number of persons detected by **emergency_room_diagnosis** is equal to:
245 + 78 + 25 + 32.

***

## Component, composite to be created and pairs to be compared:

The function requires 3 main parameters: **components**, **composites_to_be_created**, and **pairs_to_be_compared**.
* The **components** are the algorithms included in the input datasets, so in the example they would be: **emergency_room_diagnosis**, **hospitalisation_primary** and **hospitalisation_secondary**. 

* The **composites_to_be_created** are instead algorithms that are generated based on theinput components: for instance, the list (**hospitalisation_primary**, **hospitalisation_secondary**) may be interesting to generate as a composite, and could be labelled "All hospitalisation".

* The **pairs_to_be_compared**, on the other hand, are pairs of algorithms (irsepcetive of whether they are components or composites_to_be_created) that we want to compare. 
If for example we input the pair (**hospitalisation_primary**, **hospitalisation_secondary**) in **pairs_to_be_compared**, the function returns the component analysis, returning the number and the proportion of individuals that are detected in **hospitalisation_primary** only, in **hospitalisation_secondary** only and in both algorithms. 




***

## Output:

The function returns as output a new table showing the component analysis, and a figure is provided to aid interpretation. 

Continuing our example, we can define the three main parameters in this form:

*  components: **emergency_room_diagnosis**, **hospitalisation_primary** and **hospitalisation_secondary**.

* composites_to_be_created: "**H, all**", composed by both hospitalisation_primary and hospitalisation_secondary.
                                   

* pairs_to_be_compared: "**ER  vs H All**", where emergency_room_diagnosis are compared with all the hospitalisation ("H, all") and "**H primary vs H secondary**", where hospitalisation_primary is compared with hospitalisation_secondary.


The funtion will return the following figure:

<img src="https://github.com/ARS-toscana/ApplyComponentStrategy/blob/Example/figure1.PNG" width="1000" height="500">

and to complete the analysis, the following table will also be provided:

| ord_alg                      | N_00   | N_  | N_pop  | N_01 | N_10 | N_11 | ord_algA | ord_algB | PROP_   | PROP_10 | PROP_11 | PROP_01 |
|------------------------------|--------|-----|--------|------|------|------|----------|----------|---------|---------|---------|---------|
| 1: emergency_room_diagnosis  | 270833 | 380 | 271213 | 0    | 0    | 0    | -        | -        | 14,0111 | 0,0000  | 0,0000  | 0,0000  |
| 2: hospitalisation_primary   | 271036 | 177 | 271213 | 0    | 0    | 0    | -        | -        | 6,5262  | 0,0000  | 0,0000  | 0,0000  |
| 3: hospitalisation_secondary | 270917 | 296 | 271213 | 0    | 0    | 0    | -        | -        | 10,9139 | 0,0000  | 0,0000  | 0,0000  |
| 4: H, all                    | 270784 | 429 | 271213 | 0    | 0    | 0    | -        | -        | 15,8178 | 0,0000  | 0,0000  | 0,0000  |
| 5: ER    vs H All            | 270539 | 674 | 271213 | 294  | 245  | 135  | 1        | 4        | 24,8513 | 9,0334  | 4,9776  | 10,8401 |
| 6: H primary vs H secondary  | 270784 | 429 | 271213 | 252  | 133  | 44   | 2        | 3        | 15,8178 | 4,9039  | 1,6223  | 9,2916  |

<br>
Where:
<ul>
<li> <b>N</b> corresponds the the number of people classified as positive</li>
<li> <b>PROP</b> corresponds to the proportion of people classified as positive</li>
<li> <b>ord_alg</b> corresponds to the order of the algorithm </li>
</ul>
<br>
Subscripts have the following meaning:
<ul>
<li> <b>_00</b> : not detected by any algorithm</li>
<li> <b>_10</b> : detected by the right-hand member</li>
<li> <b>_01</b> : detected by the left-hand member</li>
</ul>