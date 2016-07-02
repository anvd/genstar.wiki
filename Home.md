# Gen*: Synthetic Populations Generator for Agent-Based Model

## 1. Introduction
Gen* is a synthetic population generator for agent-based simulation. It generates synthetic agent populations conforming to input data. Thanks to the GAMA integration, generated synthetic populations can be directly used in GAMA simulations. The development is Gen* is financially supported by the [French National Research Agency](http://www.agence-nationale-recherche.fr/).

## 2. Input data
In order to generate synthetic populations, Gen* needs a set of input data. These kinds of data are often available in the public census databases such as the [French National Institute of Statistics and Economic Study (INSEE)](http://www.insee.fr), the [United States Census Bureau (USCB)](http://www.census.gov), the [General Statistics Office of Vietnam (GSO)](http://http://www.gso.gov.vn/). This section describes some input data supported by Gen*.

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

The above example is the simplest kind of contingency table, a table in which each attribute has only two levels (attribute values); this is called a 2 × 2 contingency table. In principle, any number of rows and columns may be used. There may be also more than two attributes. Each attribute also has a data type, e.g., boolean, string, integer, … 

For a more detail description of the contingency table, please have a look at [this link](https://en.wikipedia.org/wiki/Contingency_table).

Gen* accepts contingency table as its input data. However, it doesn’t expect marginal totals and grand total values in the contingency table. The following paragraphs give some examples of the contingency tables that are used as Gen’s input data.

### Example 1: Contingency table of sex and age
Table 2 gives the frequency distribution of sex and age group of Bondy town’s population. This table includes two concerned attributes: “sex” and “age”. The “sex” attribute consists of two possible values: Male and Female. The “age” attribute includes the following possible values: _[0, 2], [3, 5], [6, 10], [11, 17], [18, 24], [25, 39], [40, 54], [55, 64], [65, 79], [80, 80+]_


 | Men | Women | Total
----|-----|-------|------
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
Table 3 gives the frequency distribution of the household size and the social-profesionnal category of the household head (an adult is selected as the household head). Two concerned attributes are household size and social-professional category of the household’s head. The “household size” attribute consists of the following values: 1, 2, 3, 4, 5, 6+. The “social-professional category of the household’s head” includes the following values: “Farmers”, “Carftsmen, merchants, CEOs”, “Senior managers and intermediate occupations”, “Intermediate professions”, “Employees”, “Retirees”, “Others without professional activity”.


Number of people (household size)

    | 1   | 2     | 3     | 4     | 5     | 6+     | Total
--- | --- | ----- | ----- | ----- | ----- | ------ | -----
Farmers|6|0|0|0|0|0|6
Craftsmen, merchants, CEOs|89|174|194|209|161|94|920
Senior managers and intermediate occupations|402|333|253|270|108|65|1432
Intermediate professions|740|658|614|534|219|130|2905
Employees|948|925|758|504|338|185|3659
Workers|621|727|783|903|725|470|4209
Retirees|2133|1856|528|217|110|90|4934
Others without a profesionnal activity|348|265|195|176|76|54|1114
Total|5297|4938|3325|2813|1747|1097|19207
**Table 3: Frequency distribution of Household size and social-professional category of household head**


### Example 3: Contingency table of housing’s types and housing’s number of rooms
Table 4 illustrates the frequency distribution of housing types and housing’s number of rooms. Two concerned attributes are “housing type” and “housing’s number of rooms”. The “housing type” attribute consists of the following attributes: “Main Housings”, “Occasional Housings”, “Secondary Housings” and “Vacant Housings”. The “number of rooms” attribute has the following values: _1, 2, 3, 4, 5, 6+_.


Main Housings|Occasional Housings|Secondary Housings|Vacant Housings|Total
-------------|-------------------|------------------|---------------|-----
1 room|1037|5|4|71|1118
2 rooms|3627|15|12|313|3968
3 rooms|6453|7|32|251|6743
4 rooms|4770|10|23|103|4906
5 rooms|2384|0|3|75|2462
6+ rooms|939|0|3|10|952
Total|19211|38|76|823|20149
**Table 4: Frequency disitrbution of housing types and housing’s number of rooms**


## 2.2. Inference/deduction relationship between two attributes
This data type establishes a relationship between the values of two attributes. If we know the value of one attribute, we can infer the value of other attribute. The following table gives the inference/deduction relationship between two attributes: Social-Professional Category and Hourly Net Salary. According to the relationship, if the value of “Social-Professional Category” is “Farmers”, we can deduce that the value of “Hourly Net Salary” is [5, 10].


Social-Professional Category|Hourly Net Salary
----------------------------|-----------------
Farmers|[5, 10]
Craftsmen, merchants, CEOs|[8, 20]
Managers and higher intellectual professions|[10, 18]
Intermediate professions|[10, 18]
Employees|[7, 14]
Workers|[6, 12]
Retirees|[4, 11]
Others without professional activity|[2, 7]
**Table 5: Inference/deduction relationship between “social-professional category” and “hourly net salary” attributes.**


## 2.3. Sample data
Sample data is a set of entities randomly sampled from a population. To collect the sample data, we often perform surveys on the target population. Some national statistic offices offer sample data of population under CSV files. In theory, the type of entity can be anything. However, in reality, two types of popular entities are "people" and "household". We often find two kinds of public sample data that we call single sample data and compound sample data. A single sample data is a sample data that contain representative entities on one population such as "people" or "household". A compound sample data is a sample data that contain representative entities of two populations and there is a compositional relationship, i.e., group-component relationship, between entities of the two populations. For example, a compound sample data of household-people. The following paragraphs gives examples of sample data.


### Sample data 1
The following table gives an example of a (single) sample data of "people" population. Entity of this sample has three attributes: No, Gender and Age. The sample size is 1000 people.

No|Gender|Age
----------------------------|----------------------------|-----------------
1|Male|35
2|Female|37
3|Female|60
...|...|...
1000|Male|40
**Table 6: A sample data of "people" population.**


### Sample data 2
The following table gives an example of a (single) sample data of "household" population. Entity of this sample has hour attributes: Household ID, Household Size, Household Income, Household Type. The sample has 500 entities.

Household ID|Household Size|Household Income|Household Type
----------------------------|----------------------------|-----------------|-----------------
0|1|High|type1
1|1|High|type2
2|2|Low|type3
...|...|...
500|3|Low|type2
**Table 7: A sample data of "household" population.**


### Sample data 3
The following two tables give an example of a compound sample data of "household-people". An entity of household can contain several people entities. We can consider that each table is a population (i.e., people and household). An important thing to note is that the relationship between household and people entity is established thanks to the "Household ID" attribute found in both populations.

Household ID|Household Size|Household Income|Household Type
----------------------------|----------------------------|-----------------|-----------------
0|1|High|type1
1|1|High|type2
2|2|Low|type3
...|...|...|...
400|3|Low|type2
**Table 8: A sample data of "household" population.**


Household ID|Gender|Age
----------------------------|----------------------------|-----------------
0|Male|35
1|Female|37
2|Female|60
2|Male|65
...|...|...
400|Male|40
400|Female|37
400|Male|10
**Table 9: A sample data of "people" population.**

## 3. Meta-model
### 3.1. Basic concepts
The meta-model of Gen* defines concepts for representing the input data for the generator. This section presents these concepts. To simplify the presentation, this section divides the meta-model's concepts into several parts containing closely related concepts and introduces the parts one by one.

The main purpose of Gen* is to generate synthetic populations. Therefore, we have two concepts: IPopulation and Entity. An IPopulation represents a synthetic population. An Entity represents an entity of a population. A population can contain several entities as members. An entity can contain several populations as members. This recursive structure aims to support multi-level organization of populations and entities.

![Figure 1: IPopulation and Entity](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/IPopulation_Entity.png "Figure 1: IPopulation and Entity")

**Figure 1: IPopulation and Entity**


A GenerationRule (a generation rule) encapsulates an input data (e.g., sample data, contingency table,... ) and an algorithm helping to generate the synthetic population from associated the input data. There are two types of generation rule: SampleBasedGenerationRule and SampleFreeGenerationRule. SampleBasedGenerationRule expects a sample data as input data and has an algorithm for generating the synthetic population from the sample data. SampleFreeGenerationRule includes an input data that is not sample data and an algorithm for generating the synthetic population from the input data.

![Figure 2: Generation rules](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/GenerationRules.png "Figure 2: Generation rules")
**Figure 2: Generation rules**

An ISyntheticPopulationGenerator represents the population generator. A generator is composed of a set of generation rules. We have two kinds of population generator: SampleBasedGenerator and SampleFreeGenerator. The difference between the two is on their input data. A SampleBasedGenerator bases on sample data to generate synthetic population. A sample free generate bases on other kinds of input data (not sample data) to generate synthetic population.

![Figure 3: Synthetic population generators](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Generators.png "Figure 3: Synthetic population generators")
**Figure 3: Synthetic population generators**

An AbstractAttribute represents an attribute of the entity that we would like to generate, e.g., age, sex, socio-professional category. Each entity has a set of attributes. Entities of a population share the same set of attributes. An attribute can contain a set of valid values. Both attribute and the associated attribute values must have the same data type. AbstractAttribute and AttributeValue abstract classes are the bases of different types of attributes and attributes values in Gen*. The DataType concept represents the data type of an AttributeValue.

An attribute has the following properties: name of attribute on input data, name of attribute on generated entity, data type of the attribute (and its valid values), value class of input data (i.e., unique value, range value), value class of generated entity (i.e., unique value, range value).

![Figure 4: AbstractAttribute and Attribute Value](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/AbstractAttribute_AttributeValue.png "Figure 4: AbstractAttribute and Attribute Value")

**Figure 4: Attribute and Attribute Value**

Gen* supports three types of attribute: UniqueValuesAttribute, RangeValuesAttribute and UniqueValuesAttributeWithRangeInput. There are two types of attribute value: UniqueValue and RangeValue. UniqueValue represents the unique values, e.g., male, female, 1, 2, … RangeValue encapsulates range values, e.g., [0, 2], [3, 5]. Data type of UniqueValue can be boolean, string, integer, … Data type of RangeValue only be integer and float.

An UniqueValuesAttribute can consist of several instances of UniqueValue. For example, “sex” attribute of “inhabitant” population can be represented as an instance of UniqueValuesAttribute which consists of two instances of UniqueValue. These instances has boolean data type and take “true” and “false” as values to represent “male” and “female”. “Number of rooms” attribute of household can be represented as an instance of UniquesValueAttribute. This instance contains six instances of UniqueValue having integer as data type to represent six integers: 1, 2, 3, 4, 5, 6.

An UniqueValuesAttributeWithRangeInput can consist of several instances of UniqueValue. It is a special case of UniqueValuesAttribute in which the user can define a range value as input data (e.g., 0..10, 1..1000, ...). Gen* automatically parses the range input value and initialises the valid unique values. For example, if the range input value is 0..10 then Gen* considers that the UniqueValuesAttributeWithRangeInput instance contains 11 valid unique value from 0 to 10. The data type of UniqueValuesAttributeWithRangeInput must be integer.

A RangeValuesAttribute can consist of several instances of RangeValue. For example, "age" attribute of "inhabitant" population can be represented as an instance of UniqueValuesAttribute which includes several instances of RangValue (e.g., [0..15], [16..30], [31..50], [50..100]). RangeAttributeValue can accept only numeric data type such as integer, float.


![Figure 5: Attributes and Attribute Values](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Attributes_AttributeValues.png "Figure 5: Attributes and Attribute Values")
**Figure 5: Attributes and Attribute Values**

The following figure includes the most basic concepts of the meta-model and their relationship. Each generator has a set of attributes. A generator can have one or several generation rules. The generator is responsible for generating the population. These basic concepts are abstract. We can define new kinds of attributes, generators and generation rules by subclassing these concepts. The meta-model is therefore extensible.

![Figure 6: Basic concepts](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/MetaModel_BasicConcepts.png "Figure 6: Basic concepts")
**Figure 6: Basic concepts**


### 3.2. Sample-free support
To generate the synthetic population using the sample-free approach, we use the SampleFreeGenerator and subclasses of SampleFreeGenerationRule. A SampleFreeGenerator can be composed of one or several sample free generation rules. There are currently three supported sample free generation rules: AttributeInferenceGenerationRule, FrequencyDistributionGenerationRule and CustomSampleFreeGenerationRule. An AttributeInferenceGenerationRule encapsulates an inference/deduction relationship between two attributes (e.g., table 4). A FrequencyDistributionRule represents a contingency table (e.g., table 1, table 2, table 3). If a custom free generation rules is not yet supported by Gen*, the user can implement his/her own generation rule by subclassing the CustomSampleFreeGenerationRule.

![Figure 7: Sample free generator](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/SampleFreeGenerator.png "Figure 7: Sample free generator")
**Figure 7: Sample free generator**

### 3.2. Sample-based support
To generate the synthetic population using the sample-based approach, we use the SampleBasedGenerator and subclasses of SampleBasedGenerationRule. An instance of SampleBasedGenerator includes an instance of SampleBasedGenerationRule. ISampleData encapsulate the sample input data of a sample based generation rule. Currently, there are two supported sampled based generation rule: IpfGenerationRule and IpuGenerationRule. IpfGenerationRule generates a synthetic population using the Iterative Proportional Fitting (IPF) algorithm. IPF algorithm can only control one level of population (e.g., either household or inhabitant). IpuGenerationRule generates a synthetic population using the Iterative Proportional Updating (IPU) algorithm. IPU algorithm can control two levels of population: group level population and component level population (e.g., household population and inhabitant population).

![Figure 8: Sample-based generator](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/SampleBasedGenerator.png "Figure 8: Sample-based generator")
**Figure 8: Sample-based generator**


## 4. Using Gen* as a library
Gen* can be used as a library for synthetic population generation. Currently, user can use Gen* either from a Java program or a GAMA model. Please see the corresponding sections for further detail.