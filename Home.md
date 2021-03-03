# CreateSpells


|Version	|Date	        |Authors	|Description	|Changelog
|---------	|--------------	|--------	|--------	|--------	|
|1.0		|               |Rosa Gini	|Draft in the form of a README.txt file	| |
|2.0	        |20 July 2020	|Rosa Gini	|Revision after review of Roel Elbers	| |
|3.0	        |21 July 2020	|Rosa Gini and Roel Elbers	|	|Updated context|
|5.0	        |31 Aug 2020	|Olga Paoletti	|Changes after development of premilinary version	|Added ‘dataset’ as input parameter, and specified that the output1 needs to be assigned when calling the function|

## Context
Unit of observation may have multiple observation periods, during which they may be observed by different observers. An example would be the records of the OBSERVATION_PERIODS of the ConcePTION CDM.
This function is not designed to be used to compute episode of treatment: for that functionality, which is much more sophisticated, we recommend the package AdhereR.
This function is designed to select observation window for participation of each unit of observation in the study, see recommendation C.4 in Table 2 in  (Wang SV, Schneeweiss S, Berger ML, Brown J, de Vries F, Douglas I, et al. Reporting to Improve Reproducibility and Facilitate Validity Assessment for Healthcare Database Studies V1.0. Pharmacoepidemiol Drug Saf. 2017 Sep;26(9):1018–32.)


## Purpose
CreateSpells takes as input a dataset with multiple time windows per unit of observation. Multiple categories of time windows may be recorded per unit, and time windows of the same unit may overlap, even within the same category.
The purpose of the function is creating a dataset where the time windows of the each person and category are disjoint (a time window which is disjoint form the others is called spell). Additionally, a category  ‘_overall’ is added, where time windows are processed regardless of their category. As an option, overlap of pairs of categories are also processed: each pair will be associated to spells where both values are recorded.

## Structure of input data

A dataset with multiple rows per unit of observation each containing a start date and an end date (time windows) and labelled with a categorical variable. There are no requirements on overlap of start and end dates of a same unit observation, except that they should never be missing and that start date of each row should not be after the end date. In fact, end dates may happen to be missing, but in case they are, the option replace_missing_end_date must be specified.

## Main parameters
- dataset: name of dataset
- id: variable containing the identifier of the unit of observation
- start_date: variable containing the start date
- end_date: variable containing the end date
- category (optional): categorical variable
- category_is_numeric: (optional) default FALSE. If  TRUE, the variable category is integer.
- replace_missing_end_date: (optional). When specified, it contains a date to replace end_date when it is missing.
- overlap: (optional) default FALSE. If TRUE, overlaps of pairs of categories are processed as well.
- dataset_overlap: (optional) if overlap TRUE, the name of the file containing the overlap dataset


## Structure of output data
- Output 1 (returned as output of the function):
  - id: variable containing the identifier of the unit of observation
  - spell_start_date: variable containing the start date
  - spell_end_date: variable containing the end date
  - category: categorical variable
  - spell_num: number of spell (the first has number 1)
- Output 2 (assigned in memory to the label dataset_overlap):
  - id: variable containing the identifier of the unit of observation
  - spell_start_date: variable containing the start date
  - spell_end_date: variable containing the end date
  - category: categorical variable containing pairs of categories
  - spell_num: number of spell (the first has number 1)


## Action
- Check that 
  - start_date never missing
  - end_date never missing (or replace it with the default date if the option is specified)
  - end_date always >= start_date
- If there are more than one categories, create a copy of the dataset and replace its category with ‘_overall’, append the dataset to the original one; otherwise, replace ‘category’ with ‘_overall’
- Create spell_num the identifier of the spell
  - Sort dataset per id, category and start_date
  - Gen spell_num =1 for the first row of each id, category
  - For each id, category, generate spell_num for row>1,in the following way: 
•	Generate maxenddateprevious=max(end_date) before the current row
•	set spell_num equal 
- to spell_num of the previous row if start_date of the row <= (maxenddateprevious +1)
- spell_num + 1otherwise
- Generate spell_start_date and spell_end_date as the minimum start_date and maximum end_date,, respectively, per id, category and spell_num
- This is the dataset to be kept in memory (output 1)
- If overlap=TRUE
  - Create the list of pairs of categories
  - For each pair of values A and B, create two temporary datasets: output1 restricted to category A, and output1 restricted to category B; in the two copies rename entry_spell as entry_spell_category_A, etc
  - Perform a join multi-to-multi of the two datasets, identifying the same id and the condition 
(entry_spell_category_A<=exit_spell_category_B AND exit_spell_category_A>=entry_spell_category_B) OR (entry_spell_category_B<exit_spell_category_A AND exit_spell_category_B>=entry_spell_category_A
  - generate entry_spell as max(entry_spell_category_A,entry_spell_category_B)
  - generate exit_spell as min(exit_spell_category_A,exit_spell_category_B)
  - generate category as A_B
  - sort per id and entry_spell and generate num_spell as the enumeration of rows within id 
  - append all the datasets associated to each pair
  - save the result as output 2
- resume output 1
