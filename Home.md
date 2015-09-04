# Gen*: Synthetic Populations Generator for Agent-Based Model

## 1. Introduction
Gen* is a synthetic population generator for agent-based simulation. It generates synthetic agent populations conforming to input data. Thanks to the GAMA integration, generated synthetic populations can be directly used in GAMA simulations. The development is Gen* is financially supported by the French National Research Agency.

## 2. Input data
In order to generate synthetic populations, Gen* needs a set of input data. These kinds of data are often available in the public census databases such as the [French National Institute of Statistics and Economic Study (INSEE)](http://www.insee.fr), the United States Census Bureau (USCB), the General Statistics Office of Vietnam (GSO). This section describes some input data supported by Gen*.

## 2.1. Contingency table
In statistics, a contingency table is a type of table in matrix format that displays the (multivariate) frequency distribution of the variables or attributes. In this text, variable and attribute has the same meaning so they are interchangeable.
For example, suppose that we have two attribute, sex and handedness. Sex has two values: male and female. Handedness has two values: right-handed and left-handed. Further suppose that 100 individuals are randomly sampled from a very large population as part of a study of sex differences in handedness. A contingency table can be created to display the numbers of individuals who are male and right-handed, male and left-handed, female and right-handed, and female and left-handed. Such a contingency table is shown below.



   |Right-handed | Left-handed | Total
---|-------------|--------------|-----
**Males**|43|9|52
**Females**|44|4|48
**Totals**|87|13|100
**Table 1: Example of contingency table.**

The numbers of the males, females, and right- and left-handed individuals are called marginal totals. The grand total, i.e., the total number of individuals represented in the contingency table, is the number in the bottom right corner.

The example above is the simplest kind of contingency table, a table in which eachattribute has only two levels (attribute values); this is called a 2 × 2 contingency table. In principle, any number of rows and columns may be used. There may also be more than two attributes. Each attribute also has a data type, e.g., boolean, string, interger, … 

For a more detail description of the contingency table, please have a look at [1].

Gen* accepts contingency table as its input data. However, it doesn’t expect marginal totals and grand total values in the contingency table. The following paragraphs give some examples of the contingency tables that are used as Gen’s input data.

### Example 1: Contingency table of sex and age
Table 2 gives the frequency distribution of sex and age group of Bondy town’s population. This table includes two concerned attributes: “sex” and “age”. The “sex” attribute consists of two possible values: Male and Female. The “age” attribute includes the following possible values: _[0, 2], [3, 5], [6, 10], [11, 17], [18, 24], [25, 39], [40, 54], [55, 64], [65, 79], [80, 80+]_




 | Men | Women | Total
--- | --- | ----- | -----
**< 3 years old**|1374|1418|2793
**3 to 5 years old**|1352|1375|2727
**6 to 10 years old**|2076|1879|2954
**11 to 17 years old**|2594|2568|5162
**18 to 24 years old**|2680|2529|5209
**25 to 39 years old**|5418|5979|11397
**40 to 54 years old**|5149|5591|10740
**55 to 64 years old**|2746|2741|5487
**65 to 79 years old**|2052|2208|4261
**80+ years old**|579|1220|1800
**Total**|26020|27510|53530
**Table 2: Frequency distribution of sex and age group**


### Example 2: Contingency table of household size and social-professional category
Table 2 gives the frequency distribution of the household size and the social-profesionnal category of the household head (an adult is selected as the household head). Two concerned attributes are household size and social-professional category of the household’s head. The “household size” attribute consists of the following values: 1, 2, 3, 4, 5, 6+. The “social-professional category of the household’s head” includes the following values: “Farmers”, “Carftsmen, merchants, CEOs”, “Senior managers and intermediate occupations”, “Intermediate professions”, “Employees”, “Retirees”, “Others without professional activity”.


_**TODO table 3**_

### Example 3: Contingency distribution of housing’s types and housing’s number of rooms
Table 3 illustrates the frequency distribution of housing types and housing’s number of rooms. Two concerned attributes are “housing type” and “housing’s number of rooms”. The “housing type” attribute consists of the following attributes: “Main Housings”, “Occasional Housings”, “Secondary Housings” and “Vacant Housings”. The “number of rooms” attribute has the following values: _1, 2, 3, 4, 5, 6+_.

**_TODO Table 4_**

## 2.2. Inference/deduction relationship between two attributes
This data type establishes a relationship between the values of two attributes. If we know the value of one attribute, we can infer the value of other attribute. The following table gives the inference/deduction relationship between two attributes: Social-Professional Category and Hourly Net Salary. According to the relationship, if the value of “Social-Professional Category” is “Farmers”, we can deduce that the value of “Hourly Net Salary” is [5, 10].

_**TODO Table 5**_

## 2.3. Sample data
Sample data is a set of individuals randomly sampled from a population. To collect the sample data, we often perform surveys on the target population. For example, the following table gives a sample data of a population of people of a city. The sample shows that we are interested in two attributes: Gender and Age. The sample size is 1000 people.

_**TODO Table 6**_

Gen* offers some GAML operators to transform sample data into contignecy table (frequency distribution of attributes) which then can be fed directly to the generator as input data.

## 3. Meta-model
Gen* bases on a meta-model which defines concepts for representing the input data. This section describes the Gen*’s meta-model.

TODO image