<a id="top-04"></a>

In IMMARKUS you can define a data model consisting of entity classes and properties. A well-designed data model can help ensure that you collect data in a systematic way that is tailored to the research questions the annotation process is intended to address. Data models can also help ensure consistency in collaborative research projects.

**Entity classes** are used to annotate classes of concepts or things (e.g., a city wall, a bridge, a human figure, an animal, a plant); **properties** can be used to record specific details about entity classes (e.g., name, dimension, location, identifier). You can create and view entities and properties in both [Annotation Mode](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images) and **Data Model** Mode. 

In an IMMARKUS hierarchical data model, you can define common properties that are shared between parent and child entity classes. Child classes inherit properties from parent classes. You can also define properties that are particular to child classes.

**Attention!** You cannot have two data models for the same project (or a subfolder). To have a different data model, you must create a separate project. 

# Creating Entities and Properties in the Data Model Mode

To create entities and properties in the data model mode, enter the data model mode by clicking **Data Model** on your left side bar.

1. On the upper menu bar you will see that you are editing entity classes. Click **Create New Entity Class**.
 
    ![04_designing-a-data-model_fig1](https://github.com/user-attachments/assets/8b9bec2c-1aa6-4ce0-b5f2-202aad8a5474)  
    **Figure 1**. Creating Entities in the Data Model Mode

2. Click **Entity Class** and name the entity class (e.g. "bridge”).

    •	You can select the color of each entity on the right panel.

3. 	You can define a different **Display Name**. Or you can leave it empty to display the same entity class name (e.g. "bridge")
4.	Add an **Entity Class Description** that explains the use of this entity class (e.g., "a bridge is an elevated structure across a river or other obstacles")

5.	Add/edit the properties. Click the drop down menu next to **No Properties** (circled in blue in **Figure 2**)

    <img width="952" alt="Screenshot 2024-03-02 at 23 47 22" src="https://github.com/rsimon/immarkus/assets/160752064/1f2811c5-73c9-48ce-9a51-9816c39fb390">

    **Figure 2.** Creating Properties in the Data Model Mode

6.	Click **Add Property**. This opens the property editor as shown in **Figure 3**.

    <img width="962" alt="04_designing-a-data-model_fig3" src="https://github.com/user-attachments/assets/1b5845c2-4221-438d-938e-b32c7ada79e0" />

    **Figure 3.** Adding Properties in the Data Model Mode

7.	Define the **Property Name**.

8.	Select a data type by clicking the drop-down menu under **Data Type**. You can select as many properties as you need to create a schema for your entity class. The following data types are currently available:

    ### Property Options

    * **Text** - a basic text field

    * **Number** - a numeric field

    * **Options** - a list of values to choose from
    
    * **Number Range** - a pair of numeric fields for capturing a “from–to” range (e.g., years or measurements); both fields are optional, allowing open-ended ranges

    * **URI** - a text field which validates whether the content is a URI, and which will be clickable in the interface

    * **Geo-Coordinates** - a latitude/longitude coordinate pair

    * **Measurement** – a number combined with a measurement word

    * **Color** - a color picker field for selecting and storing colors in hex code; values can also be entered manually

    * **[External Authority](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#using-external-authorities-in-annotations)** - external authority services such as [TGAZ (Temporal Gazetteer)](https://maps.cga.harvard.edu/tgaz/), [CBDB (China Biographical Database)](https://projects.iq.harvard.edu/cbdb/home), and Wikipedia.


9.	In this case the data type of "id" is **Text**. You can also add a description of the property in **Property Description**.

    <img width="953" alt="Screenshot 2024-03-02 at 23 57 34" src="https://github.com/rsimon/immarkus/assets/160752064/fdbe477b-3e09-479d-b048-57bd38f72c1d">

    **Figure 4.** Selecting a Data Type in the Data Model Mode


10.	After you have added each property, click **Save Property**. 

11.	When you have finished adding properties, click **Save Entity Class**.

	 

# Creating Parent-Child Entity Classes in the Data Model Mode

In **Data Model**, you can define common properties that are shared between parent and child entity classes. Child classes inherit properties from parent classes. You can also define properties that are particular to child classes.

You can create a child class in both annotation mode and data model mode. 

1. Click the **Create New Entity** button 

1. Define **Entity Class** (city_gate) 

1. Define **Display Name** (City gate) 

1. Select the **Parent Class** (in this case the Parent is obj_part) 

![Screenshot (495)](https://github.com/rsimon/immarkus/assets/128056738/68f14260-31e9-4a0b-99e0-93b6fe0a7586)
**Figure 5.** Creating Parent-Child Relationships

## Inherited Properties

In **Figure 5 and 6**, the child class named "city_gate" inherits all the properties from the parent class named "obj_part".  

In the Properties editor, it looks like this entity does not have any properties. This means no particular property has been added to this child class. The child class city_gate inherited all the properties from its parent class (outlined in blue) as shown on the right panel in **Figure 6**.


![04_designing-a-data-model_fig6](https://github.com/user-attachments/assets/d1f800d3-4291-42ab-86d3-7757412617b4)  
**Figure 6.**  The Child Class "city_gate" Inherits Properties from its Parent Class "obj_part" 


## Viewing Parent-Child Relationships

Classes do not need to have a parent-child relationship. Whether they do depends on your own data design. 

The entity classes for which you have created child classes have a drop-down menu (“>”) on the left (red square in **Figure 7**). 

* Click the drop-down menu to expand the parent class and you will see child classes belonging to the parent class.  

* The properties belonging to or inherited from the parent to the child class are shown in the row for the parent class.  

* In the row of the child class, you can only see the properties that have been specifically added to the child class (see the properties for "location_site" parent and "survey area" child in **Figure 7**). 

Classes that do not have children do not have a drop-down menu (blue square in **Figure 7**).  

![04_designing-a-data-model_fig7](https://github.com/user-attachments/assets/f6fd1113-1815-4c30-ab68-8bed0b800f72)  
**Figure 7.** Entity Classes in the Data Model

# Creating Relationships between Entities in the Data Model Mode

In **Data Model**, you can define connections between two entity classes through a **Relationship**.

1. Click **Relationships** on the upper menu bar. 

2. Click **Add Relationship Type** to define a new relationship.

    ![04_designing-a-data-model_fig8](https://github.com/user-attachments/assets/86a4037e-afbb-4853-963f-28bbfb1048a4)  
    **Figure 8.** Creating Relationships in the Data Model Mode

3. You can enter a name for the relationship and specify whether it is directional. In directional relationships, the source and target have relevant roles. In non-directional relationships, IMMARKUS still assigns a source and target, with the first selected entity as the source and the second as the target.

    ![04_designing-a-data-model_fig9](https://github.com/user-attachments/assets/1ae006ac-5576-466b-b316-c97fcbc36920)  
    **Figure 9.** Defining the Relationship Name, Direction, and Description

4. You can restrict the relationship to specific source and target entity classes.

    ![04_designing-a-data-model_fig10](https://github.com/user-attachments/assets/4577a0bd-e524-4bcb-9890-68251ca94ab8)  
    **Figure 10.** Restricting Entity Classes for the Source and Target in the Example Relationship "spans"

# Importing an Entity Class Model

If you want to reuse data models that you developed in other projects, you can import data models for **Entity Classes**, **[Image Metadata, and Folder Metadata](https://github.com/rsimon/immarkus/wiki/06-Working-with-Metadata#importing-data-models-for-metadata)**. You can also make use of preset data models.

To import an entity class data model, click **Import Model** (blue square in **Figure 11**).  

![04_designing-a-data-model_fig11](https://github.com/user-attachments/assets/f6df94b0-c37b-44f6-9cfc-2ca87fb378b2)  
**Figure 11.** Importing an Entity Class Data Model 

From the pop-up window you can import a model or replace the current model. Keep in mind that replacing an existing schema will remove all its entity classes (**Figure 12**).

![import model image 2](https://github.com/rsimon/immarkus/assets/128056738/1bad27ed-40a6-40f4-80b0-3805449499fe)  
**Figure 12.** Replacing the Current Data Model 

You can decide how you want to handle duplicate classes (**Figure 13**). You can either keep the existing classes that you had in your model before importing the data model (**Keep Existing** button), or you can have the existing classes replaced by the ones in the imported model (**Keep Imported** button).  


![import model image 3](https://github.com/rsimon/immarkus/assets/128056738/b811bb2b-a4e0-4310-8304-d5870b18f69e)  
**Figure 13.** Handling Duplicate Entity Classes 

The imported model can still be modified using [entity classes and properties](https://github.com/rsimon/immarkus/wiki/04-Designing-a-Data-Model#creating-entities-and-properties-in-the-data-model-mode) as described above.

[ ⤴️ Back to Top](#top-04)



