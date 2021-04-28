In this section an example of the use of "applycomponentstrategy" is proposed. 

The function receives as input a dataset containing information about the number of positives that have been detected by different algorithms and returns as output a component analysis.


## Input:

The function requires as inpout a the table in wich each row corresponds to the numerosity of one or more "sets of the algorithms". 

An example is provided:

| Narrow, meaning H | Narrow, meaning P | Possible, meaning H | Person |
|-------------------|-------------------|---------------------|--------|
| 0                 | 0                 | 0                   | 1500   |
| 1                 | 0                 | 0                   | 133    |
| 0                 | 1                 | 0                   | 137    |
| 1                 | 1                 | 0                   | 111    |
| 0                 | 0                 | 1                   | 124    |
| 1                 | 0                 | 1                   | 124    |
| 0                 | 1                 | 1                   | 120    |
| 1                 | 1                 | 1                   | 132    |

The second row has the value 1 only under the column **Narrow, meaning H**, so the value **133**, that is present in column persons, corresponds to the number of individuals classified as positive ONLY by the algorithm **Narrow, meaning H**.

The third row corresponds instead to the individuals detected by the intersection **Narrow, meaning H** and **Narrow, meaning P**, and so on.

It might be useful to see the data represented in a Venn diagram, as in the following figure:

<img src="https://github.com/ARS-toscana/ApplyComponentStrategy/blob/composites_to_be_compared/Apply_example/venn_diagramm.png" width="500" height="500">


Therefore algorithm **Narrow, meaning H** is decomposed into 4 different rows of the dataset, and the total number of persons detected by **Narrow, meaning H** will be equal to:
133 + 111 + 124 + 132.

***

## Component, composite, and composite to be compared:

The function requires 3 main parameters: **Component**, **composite**, and **composite_to_be_compared**.
* The **Component** , are the starting algorithms, so in the example they would be : **Narrow, meaning H**, **Narrow, meaning P** and **Possible, meaning H**. 

* The **composite** are instead pairs of algorithms that we want to compare. 
If for example we define the list (**Narrow, meaning H**,  **Narrow, meaning P** ) as composite, the function would return the analysis of how many individuals are detected in **Narrow, meaning H**, in **Narrow, meaning P** and in their intersection. 

* The  **composite_to_be_compared**, on the other hand, are algorithms that are considered together, but of which the function does not return a component analysis. 
If for example we define the list (**Narrow, meaning H**,  **Narrow, meaning P** ) as composite_to_be_compared, a new algorithm will be created and it will be considered similar to a component, that could be named "All Narrow".


