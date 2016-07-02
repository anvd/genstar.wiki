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


### Establishing the compositional relationship between agents
In many cases, we need to generate several synthetic populations that have the compositional relationship between agents of different populations. For example, we would like to generate two synthetic populations: a synthetic population of households and a synthetic population of people. There is a compositional relationship between agents of these populations in the sense that several “people” agents live in a “household” agent. Therefore, we need to establish the relationship between the generated agents. Gen* supports the modeler to create this relationship thanks to the IPopulationsLinker concept. This concept is realized in GAMA as the IGamaPopulationsLinker (Java) interface. To establish the relationship between generated agents of different populations, we need to follow the following steps:
1. Implement an IGamaPopulationsLinker in Java (i.e., write a class that implements the IGamaPopulationsLinker interface) which is responsible for establishing the compositional relationship between agents.
1. Generate the synthetic populations then create GAMA agents from the synthetic populations.
1. Use the “link_population” operator to ask the IGamaPopulationsLinker (implemented in step 1) to establish the relationship between agents.

The GAML pattern for creating the relationship between agents of different populations is as follows:

```
list household_population <- population_from_csv('../Household_Attributes.csv', '../Household_GenerationRules.csv', nb_of_households);
create household from: household_population returns: generated_households;
		
list people_population <- population_from_csv('../People_Attributes.csv', '../People_GenerationRules.csv', nb_of_people);
create people from: people_population returns: generated_people;
		
list<list> populations_to_link <- [ generated_households, generated_people ];
let linker_result <- link_populations('household_size_linker', populations_to_link);
```
**Table 15: Pattern for establishing the relationships between agents of different synthetic populations.**


According to table 15, we are dealing with two populations: “household” and “people”. First of all, we generate the population of “household” and create “household” agents from the generated population. Then we generate the population of “people” and create “people” agents from the generated population. After that we use the “link_populations” operator to ask the “household_size_linker” population linker to establish the compositional relationship between “household” and “people” agents. This linker puts people into a house according to the “household_size” attribute of the “household” agent.

The following table gives the source code of the IGamaPopulationsLinker interface. The “establishRelationship” method is responsible for creating the compositional relationship between agents of different populations.

```
public interface IGamaPopulationsLinker {

    public abstract void setTotalRound(final int totalRound); 
	
    public abstract int getTotalRound();
	
    public abstract int getCurrentRound();
	
    public abstract void establishRelationship(final IScope scope, final IList<IList<IMacroAgent>> populations);
}
```
**Table 16: IGamaPopulationsLinker interface.**


To develop a linker, we write a Java class that implements the IGamaPopulationsLinker interface and give the linker a name. The following table gives the code skeleton of the “household_size_linker” population linker. The “establishRelationship” method is responsible for putting people into households according to household size. The linker name can then be refered in the GAML code if we want to execute the linker (e.g., see table 14).

```
@populations_linker(name = "household_size_linker")
public class MiroPopulationsLinker implements IGamaPopulationsLinker {

    @Override
    public void setTotalRound(int totalRound) {
    }

    @Override
    public int getTotalRound() {
	return 0;
    }

    @Override
    public int getCurrentRound() {
	return 0;
    }

    @Override
    public void establishRelationship(final IScope scope, final IList<IList<IMacroAgent>> populations) {
        // putting people into households according to household’s size
    }
}
```
**Table 17: Code skeleton of “household_size_linker” population linker.**


# 5. Case studies
## 5.1. MIRO model
In MIRO (urban mobility) model, we need to generate the population of residents and households in Grenoble city. We would like to generation two synthetic populations: “people” and “household”. A household consists of several people.  For “people” entity, we need to generate the following attributes: social-professional category, age and sex. Concerning “household” entity, we would to generate “household size” attribute.

### Generating “people” population
#### Attributes
Generated attributes of “people” population are defined in the following CSV file


Name On Data|Name On Entity|Data Type|Value Type On Data|Values|Value Type On Entity
------------|--------------|---------|------------------|------|--------------------
Category|category|string|Unique|C0; C1; C2; C3; C4; C5; C6; C7|Unique
Gender|gender|bool|Unique|true; false|Unique
Age|age|int|Range|0:4; 5:17; 18:24; 25:34; 35:49; 50:64; 65:100|Unique
**Table 18: People_Attributes.csv**


#### Generation rules
The list of generation rules is defined in People_GenerationRules.csv file. We can see that this generator consists of two generation rules.

Name|File|Rule Type
----|----|---------
Distribution 1|../includes/population/People_GenerationRule1_Data.csv|Frequency Distribution
Distribution 2|../includes/population/People_GenerationRule2_Data.csv|Frequency Distribution
**Table 19: People_GenerationRules.csv**


#### Generation rule specification
The specification of our two generation rules is found in the following two CSV files. The first CSV file details the frequency distribution of social-professional category and age attributes. The second CSV file is the frequency distribution of social-professional category and gender attributes.


Category:Output|Age:Output|Frequency
---------------|----------|---------
C0|0:4|0
C1|0:4|0
C2|0:4|0
C3|0:4|0
C4|0:4|0
C5|0:4|0
C6|0:4|0
C7|0:4|0
C0|5:17|0
C1|5:17|7
C2|5:17|6
C3|5:17|0
C4|5:17|14
C5|5:17|0
C6|5:17|2876
C7|5:17|0
C0|18:24|0
C1|18:24|76
C2|18:24|102
C3|18:24|0
C4|18:24|1136
C5|18:24|0
C6|18:24|0
C7|18:24|0
C0|25:34|1253
C1|25:34|218
C2|25:34|144
C3|25:34|0
C4|25:34|97
C5|25:34|3
C6|25:34|9
C7|25:34|0
C0|35:49|2658
C1|35:49|630
C2|35:49|195
C3|35:49|0
C4|35:49|19
C5|35:49|5
C6|35:49|10
C7|35:49|0
C0|50:64|0
C1|50:64|371
C2|50:64|129
C3|50:64|2706
C4|50:64|16
C5|50:64|0
C6|50:64|2
C7|50:64|0
C0|65:100|3
C1|65:100|11
C2|65:100|1
C3|65:100|0
C4|65:100|1
C5|65:100|2123
C6|65:100|0
C7|65:100|0
**Table 20: People_GeneratiionRule1.csv**


Category:Input|Gender:Output|Frequency
--------------|-------------|---------
C0|TRUE|2221
C1|TRUE|203
C2|TRUE|301
C3|TRUE|1458
C4|TRUE|649
C5|TRUE|1035
C6|TRUE|1490
C7|TRUE|0
C0|FALSE|1693
C1|FALSE|1110
C2|FALSE|276
C3|FALSE|1248
C4|FALSE|634
C5|FALSE|1096
C6|FALSE|1407
C7|FALSE|0
**Table 21: People_GenerationRule2.csv**


### Generating “household” population
#### Attributes
We need to generate only one attribute of the “household” population: Household Size. This attribute represents the number of people in a household.


Name On Data|Name On Entity|Data Type|Value Type On Data|Values|Value Type On Entity
------------|--------------|---------|------------------|------|--------------------
Household Size|householdSize|int|Unique|1; 2; 3; 4; 5; 6; 7; 9|Unique
**Table 22: Household_Attributes.csv**


#### Generation rules
The “household” generator has one generation rule.


Name|File|Rule Type
----|----|---------
Distribution 1|../includes/population/Household_GenerationRule_Data.csv|Frequency Distribution
**Table 23: Household_GenerationRules.csv**


#### Generation rule specification
The following CSV file details the specification of the generation rule.


Household size:Output|Frequency
---------------------|---------
1|1957
2|2320
3|856
4|877
5|333
6|62
7|11
8|4
9|0
**Table 24: Household_GenerationRule_Data.csv**


#### Establishing the compositional relationship between “people” and “household”
To establish the compositional relationship between agents “people” and “household” population, we develop a Java class that implements the IGamaPopulationsLinker. We name our linker “miro_population_linker”.

```
package ummisco.genstar.gama.populations_linker;

import java.util.List;

import msi.gama.metamodel.agent.IMacroAgent;
import msi.gama.precompiler.GamlAnnotations.populations_linker;
import msi.gama.runtime.IScope;
import msi.gama.runtime.exceptions.GamaRuntimeException;
import msi.gama.util.GamaListFactory;
import msi.gama.util.IList;
import msi.gaml.extensions.genstar.IGamaPopulationsLinker;
import msi.gaml.types.Types;


@populations_linker(name = "miro_household_size_linker")
public class MiroPopulationsLinker implements IGamaPopulationsLinker {

    @Override public void setTotalRound(int totalRound) { }

    @Override public int getTotalRound() { return 0; }

    @Override public int getCurrentRound() { return 0; }

    @Override public void establishRelationship(final IScope scope, final IList<IList<IMacroAgent>> populations) {
         if (populations.size() != 2) { GamaRuntimeException.error("'populations' must contain 2 populations.", scope); }
		
        List<IMacroAgent> firstPopulation = populations.get(0);
        List<IMacroAgent> secondPopulation = populations.get(1);
		
        if (firstPopulation.isEmpty() || secondPopulation.isEmpty()) { return; }
		
        String firstSpeciesName = firstPopulation.get(0).getSpeciesName();
        String secondSpeciesName = secondPopulation.get(0).getSpeciesName();
		
        String GAML_PEOPLE_SPECIES = "people";
        String GAML_HOUSEHOLD_SPECIES = "household";
		
        if ( ( !firstSpeciesName.equals(GAML_PEOPLE_SPECIES) &&     !firstSpeciesName.equals(GAML_HOUSEHOLD_SPECIES) ) 
|| (!secondSpeciesName.equals(GAML_PEOPLE_SPECIES) && !secondSpeciesName.equals(GAML_HOUSEHOLD_SPECIES)) ) {
            GamaRuntimeException.error("Invalid GAML species. Expected [" + GAML_PEOPLE_SPECIES + ", " + GAML_HOUSEHOLD_SPECIES + "] species.", scope);
        }
		
        List<IMacroAgent> peoplePopulation;
        List<IMacroAgent> householdPopulation;
        if (firstSpeciesName.equals(GAML_PEOPLE_SPECIES)) {
	peoplePopulation = firstPopulation;
	householdPopulation = secondPopulation;
        } else {
	peoplePopulation = secondPopulation;
	householdPopulation = firstPopulation;
        }
		
        int memberAttributeSet = 0;
        int peoplePopulationIndex = 0;
        for (IMacroAgent household : householdPopulation) {
            Integer householdSize = (Integer) household.getAttribute("householdSize");
			
	// GAML field name: "member_people"
	IList<IMacroAgent> member_people = GamaListFactory.create(Types.AGENT);
			
	for (int peopleCurrentIndex = peoplePopulationIndex; peopleCurrentIndex < (peoplePopulationIndex + householdSize);  peopleCurrentIndex++) {
	    if (peopleCurrentIndex >= peoplePopulation.size()) { return; } // out of people
	        member_people.add(peoplePopulation.get(peopleCurrentIndex));
	    }
	    peoplePopulationIndex += member_people.size();
			
	    household.setAttribute("member_people", member_people);
	    memberAttributeSet++;
	}
    }
}
```
**Table 25: Java implementation of “miro_household_size_linker”.**


The implementation of the populations linker is a little bit long. However, we are interested in the “establishRelationship” method. The main idea of this method is that it iterates through two GAMA agent populations: “people” and “household” then puts people agents into household agents according to the “householdSize” attribute. The linker tries to ensure that the number of people of a household is equal to “householdSize” attribute value of the corresponding household. There may exist some household agents that don’t have any member people although the “householdSize” attribute is positive. The reason is that there is no more available people (people that are not yet belong to any household). Therefore, the linker can not assign members for these households.

To invoke this populations linker in GAML, we can use the “link_populations” operation and refer to the linker name. The following GAML sample model shows how to generate two synthetic populations (“people” and “household”) then ask the “miro_household_size_linker” population to establish the compositional relationship between “people” and “household” agents.


```
/**
 *  Author: voducan
 *  Description: 
 */

model household_with_people

global {
	
	int nb_of_people <- 14821;
	int nb_of_households <- 6420;

	init {
		list miro_household_population <- population_from_csv('../includes/population/Household_Attributes.csv', '../includes/population/Household_GenerationRules.csv', nb_of_households);
		create household from: miro_household_population returns: generated_households;
		
		list miro_people_population <- population_from_csv('../includes/population/People_Attributes.csv', '../includes/population/People_GenerationRules.csv', nb_of_people);
		create people from: miro_people_population returns: generated_people;
		
		list<list> populations_to_link <- [ generated_households, generated_people ];
		let linker_result <- link_populations('miro_household_size_linker', populations_to_link);
		
		
		// TODO: open the "household" population browser and have a look at the "member" list to verify the linker result
		
	}
}

species people {
	
	string category;
	bool gender;
	int age;
	
	
	aspect base {
		draw circle(2) color: #yellow;
	}
}

species household {
	int householdSize;
	list<people> member_people;
}

experiment miro_household_with_people type: gui {
	output {
		
	}
}
```
**Table 26: Sample model of populations linker usage.**


After loading the “miro_household_with_people” experiment in GAMA, we can inspect “household” agents to see that “member_people” list contains “people” agents as members.