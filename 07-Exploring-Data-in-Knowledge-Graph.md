<a id="top-08"></a>
The **Knowledge Graph** (**Figure 1**) organizes data from all sources (folders and images) and allows you to view and query these sources, all data and metadata annotations, and the relations you established between them. You can also navigate to the desired content from the knowledge graph, and export your search results.   

# Default View 

## Nodes and Edges in the Graph

The default view shows all images (blue nodes) and entity classes (green nodes). Edges between images and annotations are shown as blue lines, with the weight indicating the number of connections. Edges representing parent-child relationships between entity classes in your data model are shown as green dashed lines.

To add subfolders as nodes to the default view, see [Show Subfolders as Nodes](https://github.com/rsimon/immarkus/wiki/07-Exploring-Data-in-Knowledge-Graph#show-subfolders-as-nodes). 

Use the scroll wheel on your mouse to **zoom** in and out of the knowledge graph. To **pan** the graph across the screen, click on an empty space on the graph and drag your cursor across the screen. 

![07-fig1](https://github.com/user-attachments/assets/00d26dba-98f2-4941-87e4-1b89ab306de2)     
**Figure 1.** Default View of Knowledge Graph 

Hovering over a node highlights its related nodes and edges. When hovering over an annotation edge, a tooltip displays the number of annotations connected to the corresponding image.

![07-fig2](https://github.com/user-attachments/assets/5803b7ed-c89a-4d2d-9173-9970ab36cfb7)  
**Figure 2.** Highlighting Connections by Hovering Over the Node "platform"

![07-fig3](https://github.com/user-attachments/assets/66afd2b0-2c1b-4ab4-a0d7-54bb0960372c)  
**Figure 3.** Tooltip Displaying the Number of Annotations Linked to an Image


## View Options and Controls

* **Legend Panel**:  Displays a guide to what each node and edge represents in the graph.  

    ![07-fig4](https://github.com/user-attachments/assets/14806ae1-2ea4-4dd3-87e6-dbacf53868c9)   
    **Figure 4.** Legend Panel in the Knowledge Graph

* **Full Screen Expander**: Click the **expand** button (outlined in blue in **Figure 5**) to view the graph in full-screen mode.  
    
    ![07-fig5](https://github.com/user-attachments/assets/bf99ffad-c6bc-4f69-b499-d7e4c44e7510)  
    **Figure 5.** Viewing the Knowledge Graph in Full-screen Mode  

* **Graph Search**: Click the **magnifying glass** (outlined in blue in **Figure 6**) icon to open the graph search dialog box and enter search conditions. See [Knowledge Graph Search](07-Exploring-Data-in-Knowledge-Graph#knowledge-graph-search) for more more details on graph search and export.
    
    ![07-fig6](https://github.com/user-attachments/assets/80aa9442-4f75-4e1a-9825-2200d6ee83dc)  
    **Figure 6** Opening the Graph Search Dialog Box

* **Settings**: Click the **Settings** button to customize the knowledge graph view (see [Settings](https://github.com/rsimon/immarkus/wiki/07-Exploring-Data-in-Knowledge-Graph#settings)). 
    
    ![07-fig7](https://github.com/user-attachments/assets/706cfd1d-0e24-42b7-916d-3e96e02fad34)   
    **Figure 7** Adjusting the Knowledge Graph View in the Settings Panel 

* **Details Panel**: Clicking on a node expands a panel on the right, showing its associated annotations, images, relationships, and metadata. You can also navigate to the image in the [**Annotation Mode**](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images) from here.

    ![07-fig8](https://github.com/user-attachments/assets/f8a820d4-1608-4338-bce9-54b626cbcacb)  
    **Figure 8** Navigating to the Details Panel for the Selected Entity Class "moat"


# Settings 

From Settings you can change the way the data is displayed. Clicking on the **Settings** icon on the bottom right corner of the knowledge graph will take you to a menu with several options. You can combine selections from those options to adapt the graph to your needs.  

## Choose Graph Type

You can choose to visualize your data in **Hierarchy & Annotations** mode, which shows the data model structure and entity annotations, or in **Relationships** mode, which shows the relationship annotations you created between entity classes. 

![07_exploring-data-in-knowledge-graph_fig9](https://github.com/user-attachments/assets/3887953f-1a62-4dfa-a5c8-c2f1418adb6f)  
**Figure 9.** Choosing **Hierarchy & Annotations** Mode for the Knowledge Graph


## Hide Labels 

**Hide labels** hides text labels from the graph. You can further choose to only hide **Image** labels or **Entity Class** labels. If **Subfolder** nodes have been activated, their labels can also be hidden. When labels are hidden, you can still read individual labels by hovering over individual nodes (**Figure 10**). 

![07_exploring-data-in-knowledge-graph_fig10](https://github.com/user-attachments/assets/bd7f896b-6a12-4542-b238-de6bd42610cc)  
**Figure 10.** Hiding Image Labels in the Knowledge Graph with the Label 康熙_隰州志_30.png Made Visible by Hovering over the Node 

## Show Subfolders as Nodes  

**Show subfolders as nodes** allows you to see the distribution of your images and entities across subfolders (crimson nodes on **Figure 11**), and provides access to the metadata of the source of your images.
 
![07_exploring-data-in-knowledge-graph_fig11](https://github.com/user-attachments/assets/c368d922-585a-4047-90ca-85092783a54d)  
**Figure 11.** Showing Subfolders as Nodes  

## Hide Unconnected Nodes  

**Hide unconnected nodes** hides unused entity classes and images without entity annotations, thus focusing the graph on annotated content. 

![07_exploring-data-in-knowledge-graph_fig12a](https://github.com/user-attachments/assets/d105d9d8-b2b2-469f-a892-c285df58a9a1)  
**Figure 12a.** Before Selecting "Hide unconnected nodes": Image Nodes without Annotations Displayed as Unconnected Nodes

![07_exploring-data-in-knowledge-graph_fig12b](https://github.com/user-attachments/assets/870ebd99-eb99-4dd7-a0d5-8cc48a1ab9bc)  
**Figure 12b.** After Selecting "Hide unconnected nodes": Image Nodes without Annotations are Hidden

# Nodes
You can inspect individual nodes, move them, and pin them on the knowledge graph (**Figure 13**).  Click and drag a node to pin it on the knowledge graph. To unpin a node, click on the pin icon at the bottom of the screen (outlined in blue). 

![07-fig13](https://github.com/user-attachments/assets/9cd7a553-b943-4729-a0e8-fc29c15b94a1)  
**Figure 13.** Pinning the Node "tower" on the Knowledge Graph 


## Entity Class Nodes 

To see all annotations belonging to a specific entity class, click on an entity class node (in this case _hall building_) (**Figure 14**). You can see an overview of the related annotations and relationships for this entity class (underlined in **Figure 14**). 

You can use the **expand icon** (outlined in **Figure 14**) to open the menu for the image containing the annotation. Click **Open image**  to access the individual annotations for this image in the annotation view, or **Add to workspace** to group it there with other images. When you return to the Knowledge Graph, the browser memory will have retained the selected view and node.

If the image is already in your workspace, it is marked with a green icon (circled in **Figure 14**).

![07-fig14](https://github.com/user-attachments/assets/cf21daa4-2b26-46b4-9054-683b56905f05)  
**Figure 14.** Clicking on an Individual Entity Class to Select it

You can hover over a snippet to see an enlarged view of the annotation.

![07-fig15](https://github.com/user-attachments/assets/f2b49938-9c87-40c7-9009-a64c8c8a6df1)  
**Figure 15.** Hovering over an Annotation Snippet to See an Enlarged View

## Image Nodes 

If you want to see all entity classes and relationships annotated on an individual image, click on an image node (**Figure 16**). You can hover over an annotation snippet to see an enlarged preview. 

You can use the **expand icon** (outlined in **Figure 16**) to open the menu for the image. Click **Open image** to see it in the annotation view or **Add to workspace** to group it there with other images. When you return to the Knowledge Graph, the browser memory will have retained the selected view and node.

If the image is already in your workspace, it is marked with a green icon (circled in **Figure 16**).

![07-fig16](https://github.com/user-attachments/assets/d3c6fcd8-98dc-40d0-a4be-c91f1ecb44d9)  
**Figure 16.** Clicking on an Individual Image Node in the Knowledge Graph to Select it  

To view and modify image metadata in the **Knowledge Graph** view, select an image node and click on the **Metadata** button (outlined in blue).  From here you can also select a predefined schema and fill out image metadata (**Figure 17**). 

![07_exploring-data-in-knowledge-graph_fig17](https://github.com/user-attachments/assets/868d3e08-6159-4cf9-a942-7ab85eca5560)  
**Figure 17.** Viewing and Modifying Image Metadata in the Knowledge Graph 


## Subfolder Nodes 

By clicking a subfolder node, you can view the total number of images in the folder and access its metadata (underlined in **Figure 18**). To navigate to the subfolder, click the **Open** button (outlined in blue). When you return to the Knowledge Graph, the browser memory will have retained the selected node. 
 
![07-fig18](https://github.com/user-attachments/assets/fad7ddac-091e-4f4d-9ee1-7d2c8ffb16af)  
**Figure 18.** Selecting a Subfolder Node to View Its Metadata 

To deselect a node in order to explore other nodes, click anywhere outside the selection or close the right panel.

# Knowledge Graph Search 

In **Graph Search** you can search and filter images in the current project according to metadata and/or properties; you can also export the results of your search.  

Start searching by clicking the magnifying glass icon (outlined in blue on **Figure 19a**). 

In **Hierarchy & Annotations** you can search either subfolders by metadata, or images by (image or subfolder) metadata, entity classes, or notes. For IIIF resources, you can also search subfolders and images using the fetched IIIF metadata.

In **Relationships mode**, you can search entity classes or images by the relationships that were added in annotation. 

You can further explore the search results by selecting individual nodes to view image or node data and/or by hovering over nodes to view the nodes to which they are related.

![07_exploring-data-in-knowledge-graph_fig19a](https://github.com/user-attachments/assets/acfcb289-d7bf-426a-b74a-84f5e563626c)  
**Figure 19a.** Searching Images with *bridge* Entities in Graph Search  

![07_exploring-data-in-knowledge-graph_fig19b](https://github.com/user-attachments/assets/e6514c1b-16b7-40a1-9196-0dc0082e8a02)  
**Figure 19b.** Hovering over an Image Node in the Search Results for Images with *bridge* Entities


## Graph Search Options

In the **Graph Search** dialog box, you can define conditions or combinations of conditions to query metadata, annotations, and their relationships within the knowledge graph.

### Basic Search
* Hierarchy & Annotations Mode
  - Search for **Subfolders** by metadata or IIIF metadata (if applicable)
  - Search for **Images** by metadata or IIIF metadata (if applicable)
  - Search for **Images** by annotated entity or note
  The number of images matching the query is displayed at the bottom right of the **Graph Search** dialog box (outlined in **Figure 21**).

  ![07-fig20](https://github.com/user-attachments/assets/69c4a595-0f1e-4b76-9779-5e0fbc56c07f)  
  **Figure 20** Searching for Subfolders with *place_covered* Metadata as 汾陽  

  ![07-fig21](https://github.com/user-attachments/assets/7923254c-68ef-42dd-8975-afda0bc63ccc)  
  **Figure 21** Searching for Images with *city_wall_moat* Entity  

* Relationships Mode
  - Search for **Entity Classes** by relationship
  - Search for **Images** by relationship

  ![07-fig22](https://github.com/user-attachments/assets/7e659ac3-903e-405d-9e20-cd1859438a11)  
  **Figure 22** Searching for Entity Classes with the *crossing* Relation

The number of 

### Adding and Managing Conditions
* Click **Add Condition** to add an and/or condition to your search (outlined in blue in **Figure 22**). 
* Click **Sub-Condition** to further filter on properties of an entity class (outlined in green in **Figure 22**). 
* Click **Dustbin** icon (outlined in red in **Figure 22**) to delete conditions or sub-conditions. 
* Click **Clear All** button (outlined in yellow in **Figure 22**) to reset the search. 

![07-fig23](https://github.com/user-attachments/assets/ff335fe0-47ee-4d31-a82d-0f3ebda7bd8b)  
**Figure 23** Searching for Images with Both *brick_arrangement* Textured City Wall Gates and Bridges

## Fetching Graph Search Result to Workspace

You can fetch the results of your graph search to your workspace. Click **Open in workspace** at the right bottom of the graph search window to open the images from your search results in your workspace. 

![07-fig24](https://github.com/user-attachments/assets/9f7bde47-dde2-4e13-9fa5-f6d2602dac47)  
**Figure 24** Fetching Graph Search Result to Workspace

## Exporting Graph Search Result

Click **Export Search Result** to export the results of your search to an .XLSX file. 


![07_exploring-data-in-knowledge-graph_fig25](https://github.com/user-attachments/assets/542fdb1d-e1bb-4dc0-a5f6-5e824b13cf3d)  
**Figure 25** Exporting Query Results of Annotated Relationships from the Knowledge Graph

![07_exploring-data-in-knowledge-graph_fig26](https://github.com/user-attachments/assets/eccaae43-2dcf-4de9-85d8-c073380fcd7f)  
**Figure 26** Exporting Annotations, Relationships, and Full Metadata from an Image Search in the Knowledge Graph

# Combining Projects to Integrate them into a Single Knowledge Graph
You can merge multiple IMMARKUS projects to create a unified knowledge graph that connects related content. This makes it easier to explore relationships among overlapping or complementary materials within a single, integrated view. If entity classes overlap between projects, you can choose which one to retain or adjust your data model JSON file to unify them as needed.

For example, as shown in **Figure 27**, combining city maps from gazetteers and site images from archaeological reports allows for a comparative analysis of how the same infrastructure (e.g., the Yangzhou city wall) and its components (e.g., moat, watergate, barbican) are represented across different sources. 

![07_exploring-data-in-knowledge-graph_fig27](https://github.com/user-attachments/assets/2bfff79b-2e98-4c95-bd2d-5513f3c0cad7)  
**Figure 27.** Navigating Representations of the Barbican of the Yangzhou City Wall in a Gazetteer City Map (Outlined in Blue) and an Archaeological Site Image (Outlined in Yellow) in an Integrated Knowledge Graph


## Merging Data Models from Different Projects

Before merging data models, it is recommended to back up all projects.

To merge data models from different projects:

1. Open one of the projects in IMMARKUS.
2. Click **Export** in the left sidebar and select **Data Model**.
3. Export **Entity Classes**, **Relationship Types**, **Image Metadata Schemas**, **Folder Metadata Schemas** separately. 
 
    ![07_exploring-data-in-knowledge-graph_fig28](https://github.com/user-attachments/assets/5b235b17-cfe7-40c6-9e20-4e6e61b6b1d5)  
    **Figure 28.** Exporting Data Model Components in Project A for Merging

4. Open the second project in a new window.
5. Click **Data Model** in the left sidebar.
6. Under **Entity Classes**, click **Import Model** and then **Upload Datamodel File** in the pop-up window. You can choose whether to keep or replace existing classes when overlaps occur.  

    ![07_exploring-data-in-knowledge-graph_fig29](https://github.com/user-attachments/assets/044cf17b-f45f-4bff-a35a-478c4e73545a)  
    **Figure 29.** Importing Entity Classes from Project A into Project B for Merging

7. Repeat the same process for **Relationship Types**, **Image Metadata Schemas**, and **Folder Metadata Schemas**.
8. Click **Export** in the left sidebar and select **Data Model** to export the merged models.


## Importing a Merged Data Model into a Consolidated Project
1. Combine the image folders from different projects into a new consolidated project folder. (For details, see [Merging Folders into a Consolidated Project](https://github.com/rsimon/immarkus/wiki/02-Importing-Images#merging-folders-into-a-consolidated-project))
2. Open the consolidated folder in IMMARKUS.
3. Click **Data Model** in the left sidebar.
4. Under **Entity Classes**, click **Import Model** and then **Upload Datamodel File** in the pop-up window to import the merged entity classes.  

    ![07_exploring-data-in-knowledge-graph_fig30](https://github.com/user-attachments/assets/ec0196ff-c1aa-4a03-89b0-009f8a92ed2e)  
    **Figure 30.** Importing Merged Entity Classes into the Consolidated Project

5. Repeat the same process for **Relationship Types**, **Image Metadata Schemas**, and **Folder Metadata Schemas**.
6. Click **Knowledge Graph** in the left sidebar to view the integrated knowledge graph across the combined projects. 
 
    ![07_exploring-data-in-knowledge-graph_fig31](https://github.com/user-attachments/assets/26628e56-ae72-4307-8781-8a2d5821eb2b)  
    **Figure 31.** Viewing the Integrated Knowledge Graph in the Consolidated Project

7. You can continue annotating images and creating relationships in the consolidated project using the merged data model.


[ ⤴️ Back to Top](#top-08)

