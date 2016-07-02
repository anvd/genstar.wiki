Gen* is integrated with [GAMA platform](https://github.com/gama-platform/gama). It offers a set of GAML operators allowing the modeller to invoke Gen* supported operations from a GAMA model. Instructions for the installation of Gen*'s GIT version can be found [here](https://github.com/anvd/genstar/wiki/Installing-the-GIT-version). A set of example GAMA models is bundled in the "ummisco.genstar.gama.models" project to illustrate how to use different Gen* supported operations from GAMA model. For further detail, please explore their code and execute them in GAMA.

This section presents an example of how we can generate synthetic populations using the frequency distribution approach using GAML operators.

## Example: Generating a synthetic population using the frequency distribution approach
In order to generate a synthetic population, the first step is to prepare input data according to the approach in use. The second step is to use the appropriate GAML operator(s) to generate the synthetic population from the input data. This section details these two steps.

### Preparing input data
Input data for this generation are formulated as the following files:
* A properties file
* A CSV file defining the attributes that we want to generate
* A CSV file listing the generation rule files
* One or several CSV files defining the generation rule(s)

Note: Comma (,) is used as the delimiter between elements of the CSV files.

#### Properties file
A Gen* operation often requires many input parameters. Properties file offer a convenient way to group many input parameters into one place. Each parameter can either be mandatory or optional.
This properties file define the following information (properties):
* POPULATION_NAME (mandatory): name of the generated population
* ATTRIBUTES (mandatory): path to the attributes file
* GENERATION_RULES (mandatory): path to a file containing the list of frequency distribution generation rules (i.e., contingency tables)
* ANALYSIS_OUTPUT_FOLDER (optional): path to the folder containing the analysis of the generation result


```
POPULATION_NAME=people
ATTRIBUTES=../includes/population/people_attributes.csv
GENERATION_RULES=../includes/population/people_generation_rules.csv
ANALYSIS_OUTPUT_FOLDER=../includes/population/result_analysis
```
**Table 1: Properties file (people_population.properties)**


#### Attributes file
This CSV file contains the specification of the population attributes. The first line is the file header. Each of the following lines defines an attribute. The following table describes the file header.


Order|Content|Signification
-----|-------|-------------
1|Name On Data|attribute name on input data
2|Name On Entity|attribute name on generated entity. An attribute with the same name is declared on the (generated) GAMA agent/species.
3|Data Type|attribute data type
4|Value Type On Data|attribute value type on input data. There are two attribute value types: Unique (for UniqueAttributeValue) and Range (for RangeAttributeValue). A range value consists of a min value and a max value which are delimited by a colon (min_value:max_value).
5|Values|a list of attribute values. Each attribute value is delimited by a semicolon (;). Attribute values type is defined by “Value Type On Data”.
6|Value Type On Entity|attribute value type on generated entity. There are also two attribute value types (Unique and Range) as attribute value type on input data.
**Table 2: Header of the attribute file.**

The following table gives the attributes file of this example.

```
Name On Data,Name On Entity,Data Type,Value Type On Data,Values,Value Type On Entity
Category,category,string,Unique,C0; C1; C2; C3; C4; C5; C6; C7,Unique
Gender,gender,bool,Unique,true; false,Unique
Age,age,int,Range,0:4; 5:17; 18:24; 25:34; 35:49; 50:64; 65:100,Unique
```
**Table 3: Attributes file (people_attributes.csv)**


The first line is the file header.
The second line is the declaration of the “Category” attribute. “category” is the attribute name on GAMA agent. The data type is string. Value types on data and on entity are unique values. Possible attribute values include 8 values (C0 -> C7).
The third line is the declaration of the “Gender” attribute. “gender” is the attribute name on GAMA agent. This is a boolean attribute with unique value type on both input data and entity. Two possible values are true and false.
The fourth line is the declaration of the “Age” attribute.  “age” is the attribute name on GAMA agent. This is an integer attribute. Value type on data is range. Value type on GAMA agent attribute is unique. Possible values are 0:4; 5:17; 18:24; 25:34; 35:49; 50:64; 65:100. To generate a unique value from a range value, Gen* selects a random unique value within the generated range value. For example, the generated range value (from the possible values) is 18:24. The randomly selected unique value can be 20.

For the sake of clarity in this document, from now on, the comma delimiter won’t appear in the CSV file anymore. The CSV file will be presented in the following tabular format.


Name On Data|Name On Entity|Data Type|Value Type On Data|Values|Value Type On Entity
------------|--------------|---------|------------------|------|--------------------
Category|category|string|Unique|C0; C1; C2; C3; C4; C5; C6; C7|Unique
Gender|gender|bool|Unique|true; false|Unique
Age|age|int|Range|0:4; 5:17; 18:24; 25:34; 35:49; 50:64; 65:100|Unique
**Table 4: Attribute file showed in tabular format.**

#### Generation rules file
This file contains a list of paths to frequency distribution generation rule files. Each path is on one line. The following table gives the content of the generation rule list file of this example. The list includes two paths.


../includes/population/People_GenerationRule1_Data.csv
../includes/population/People_GenerationRule2_Data.csv
**Table 5: Example of Generation rule list (people_generation_rules.csv)**

#### Frequency distribution generation rule specification
A frequency distribution generation rule is defined in a CSV file. This following two tables  detail the specification of two frequency distribution generation rules of this example. It is in fact a contingency table with a slight modification to determine where an attribute in Input or Output.


Category:Output|Age:Output|Frequency
---------------|----------|---------
C0|0:4|0
C1|0:4|0
C2|0:4|0
C3|0:4|0
C4|0:4|0
C5|50:64|0
C6|50:64|2
C7|50:64|0
...|...|...
C4|65:100|1
C5|65:100|2123
C6|65:100|0
C7|65:100|0
**Table 6: Frequency distribution generation rule 1.**


Category:Input|Gender:Output|Frequency
--------------|-------------|---------
C0|TRUE|2221
C1|TRUE|203
C2|TRUE|301
...|...|...
C5|FALSE|1096
C6|FALSE|1407
C7|FALSE|0
**Table 7: Frequency distribution generation rule 2.**

The first line is the file header. The last element of the header is the distribution frequency (Frequency). Other elements of the header are written under the following format: “attribute name”:”attribute type”. “attribute name” is the attribute name. “attribute type” can take either Input or Output as value. The “Input” attribute type means that Gen* reads the attribute value from the generated entity in order to decide the value of the "Output" attribute(s). The “Output” attribute(s) type means that Gen* generates the attribute value basing on the value of "Input" attribute(s).

### Synthetic population generation
After preparing input data, we use the appropriate GAML operator to generate the synthetic population.
In order to generate a synthetic population following the frequency distribution approach, we use the "frequency_distribution_population" operator. This operation expect a properties file defining the necessary input data.

The operator returns a list that contain the generated population. The generated population can be fed to the "genstar_create" statement to initialise GAMA agents from a synthetic population generated by Gen*. The pattern for generating synthetic population in Gen* then creating agents in GAMA is as follows:

```
list generated_synthetic_population <- generate_synthetic_population_operator(path_to_properties_file);
genstar_create species_name from: generated_synthetic_population;
```
**Table 8: Pattern for creating GAMA agents from a generated synthetic population.**

Therefore, the first step is to generate a synthetic population using the appropriate approach (e.g., frequency distribution, ipf, ipu, ...). The second step is to use the "genstar_create" statement to initialize GAMA agents from the generated population.

The following table shows how to initialize the synthetic population and create GAMA agents in this example. A important point to note is that the population defined in the properties file should match an existing species in the GAMA model. Attributes defined in the attributes file should match the attributes of the GAMA species.
```
list generated_people_population <- frequency_distribution_population('../includes/population/people_population.properties');
genstar_create people from: generated_people_population;
```
**Table 9: Generating "people" population and creating GAMA agents of "people" species.**