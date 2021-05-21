 1.  Check that the assumptions of the parameters are correct (eg that all required parameters are included, that their assignment is coherent, etc), otherwise throw a error
 2. Create as many variables as the number of *composites_to_be_created* list, and each such variable is 1 if any of the *algorithms* associated to the list is 1
 3. If *intermediate_output*=T save the resulting dataset as *intermediate_output_name*
 4. Aggregate the dataset by the list of *algorithms* (both *components* and *composites_to_be_created*) and possibly by strata, by counting the rows (if individual=T) or summing *count_var* (otherwise)
5. For each *algorithm* in c(components, composites_to_be_created, pairs_to_be_compared) generate one row (per strata, if any)
    - For each *component algorithm* a variable nameN_ containing the number of individuals in the algorithms
    - For each *pairs_to_be_compared algorithm*
      - Two variables _algA and _algB containing the pair of integer associated to the component (‘A’ being the first and ‘B’ the second)
      - A variable nameN_10 containing the number of individuals in the *algorithm* A but not in B
      - A variable nameN_11 containing the number of individuals both in *algorithm* A and B
      - A variable nameN_01 containing the number of individuals in the *algorithm* B but not in A
    - In both cases, a variable nameN_pop containing the number of the individuals in the population (in the stratum, if any)
6. Compute proportions of all the nameN over nameN_pop, scaled by K
7. If figure=T, also the function **CreateFigureComponentStrategy** will be activated. It will generate a bar graph figure as in the example
8. Return the dataset
