### ApplyComponentStrategy
  - **dataset (str)**: name of the dataset to be processed
  - **individual (boolean, default = F)**: whether the dataset is at individual level (T) or a dataset of counts (F, the default)
  - **components (list of str, default = NULL)**: list of the names of the binary variables associated to the components
  - **labels_of_components (list of str, optional, default = components)**: this list must have the same length as –components-; each string is the label of the corresponding component
  - **composites_to_be_created (list of integers, default = NULL)**: Each list is associated to a composite algorithm, the integers refer to the components or, iteratively, to the composites just defined: list(1, 5, 6) means that the composite will include 1 OR 5 OR 6, where 1, 5 and 6 are the order of components or composites already defined
  - **labels_of_composites_to_be_created (list of str)**: This list must have the same length as -composites_to_be_created-; each string is the label of the corresponding composite (eg "Hospital primary or secondary diagnoses").
  - **pairs_to_be_compared (list of pairs of integers, default = NULL)**: each pair contains orderings of algorithms in the list c(components, composite_to_be_compared algorithms); every pair represents a comparison: the individuals in the left hand element only, those in the right hand element only, and those in the overlap will be computed and represented; 
  - **labels_of_pairs_to_be_compared (list of str, optional, default=pairs_to_be_compared)**: this list must have the same length as -pairs_to_be_compared-; each string is the label of the corresponding comparison; it is recommended to use very expressive lables, indicating the left hand element vs the right hand element (eg "Hospital vs emergency room").
  - **intermediate_output (boolean, only default=F)**: whether an intermediate individual-level dataset is saved for later analysis
  - **intermediate_output_name (str, only if intermediate_output=T, default=intermediate_output_dataset)**: if intermediate_output=T this is the name assigned to the intermediate dataset
  - **expected_number (str, optional)**: variable containing the number of persons expected to be observed with the study variable of interest (in the corresponding stratum, if any)
  - **count_var (str, only if individual=F)**: name of the variable containing the counts
  - **strata (list of str, optional)**: list of the names of the variables containing covariates or strata
  - **nameN (str, default: ‘N’)**: prefix of the variables in the output dataset counting occurrences of algorithms 
  - **namePROP (str, default: ‘PROP’)**: prefix of the variables in the output dataset counting proportion of individuals detected by the algorithm 
  - **K (int, default=100)**: scale of the proportions
  - **namevar_10 (str)**: proportion of individuals in the algorithm A but not in B, scaled by K.
  - **namevar_11 (str)**: proportion of individuals both in the algorithm A and B, scaled by K.
  - **namevar_01 (str)**: proportion of individuals in the algorithm B but not in A, scaled by K.
  - **namevar_ (str)**: proportion of individuals in the population, scaled by K.
  - **namevar_TRUE**: (str, optional, default = NULL) Variable containing the proportion of persons (scaled by K) expected to be observed with the study variable of interest
  - **namevar_strata (vector of str, optional, default = NULL)**: vector of the names of the variables containing covariates or strata.
  - **namevar_labels (str)**: variable containing labels.
  - **dirfigure (str)**: directory where figure is saved.
  - **figure_name (str, default = "figure")**: namefile assigned to the figure. Path is NOT included in the name,if any. The figure is saved in ".pdf".


### CreateFigureComponentStrategy 
 
  - **dataset**: name of dataset 
  - **numcomponents**: number of components
  - **namevar_10 (str)**: proportion of individuals in the algorithm A but not in B, scaled by K.
  - **namevar_11 (str)**: proportion of individuals both in the algorithm A and B, scaled by K.
  - **namevar_01 (str)**: proportion of individuals in the algorithm B but not in A, scaled by K.
  - **namevar_ (str)**: proportion of individuals in the population, scaled by K.
  - **namevar_TRUE (str, optional, default=NULL)**: variable containing the proportion of persons (scaled by K) expected to be observed with the study variable of interest
  - **namevar_strata (vector of str, optional, default=NULL)**: vector of the names of the variables containing covariates or strata.
  - **namevar_labels (str)**: variable containing labels.
  - **K (int, default=100)**: scale of the proportions.
  - **dirfigure (str)**: directory where figure is saved.
  - **figure_name (str, default="figure")**: namefile assigned to the figure. Path is NOT included in the name, if any. The figure is saved in ".pdf".
