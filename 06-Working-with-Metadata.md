<a id="top-06"></a>
# Creating a Metadata Schema

You can create a metadata schema in the **Data Model** view. You can record metadata at the folder (or subfolder) level as well as at the individual image level. 
- The [Image Metadata Schema ](https://github.com/rsimon/immarkus/wiki/06-Working-with-Metadata#adding-a-metadata-schema-for-individual-images) defines how you describe individual __image files__ in your collection.
- The [Folder Metadata Schema](https://github.com/rsimon/immarkus/wiki/06-Working-with-Metadata#adding-a-folder-metadata-schema) defines how you record information about the __directory folders__ in your collection. This can be useful if your folder contains images from the same book, artwork, or publication, so that you do not have to enter in the same metadata information for each individual image in the subfolder.

## Adding a Folder Metadata Schema

1. In the **Data Model** view, go to the **Folder Metadata** tab and click **New Folder Schema**. 

    ![06_working-with-Metadata_fig1](https://github.com/user-attachments/assets/5e145140-f4de-4e07-9834-e16e8d133003)  
    **Figure 1**. Examples of Folder Metadata Schemas

2.  Metadata categories are added in the same way as properties for entity classes with similar [property options](https://github.com/rsimon/immarkus/wiki/04-Designing-a-Data-Model#property-options).  

    <img width="837" alt="Screenshot 2024-03-03 at 00 39 13" src="https://github.com/rsimon/immarkus/assets/160752064/2e5a7224-4522-412d-bced-84a3339a2852">

    **Figure 2.** Adding a Schema for Folder Metadata

3. Add a metadata field under **Property Name** ("author_cbdb_id”) and select a **Data Type** ("External Authority"-select at least one external authority, such as CBDB). Click **Save Property**. 

    ![image](https://github.com/rsimon/immarkus/assets/160752064/176eef10-9fed-40d0-a389-8e6fd8467c92)

    **Figure 3.** Setting a Data Type in a Folder Metadata Schema

4. Be sure to click **Save Schema** after you are done adding properties.

   ![image](https://github.com/rsimon/immarkus/assets/160752064/d5aee4f8-e1e1-45ae-9eaf-59697121c520)

    **Figure 4.** Saving a Folder Metadata Schema

## Adding a Metadata Schema for Individual Images

A metadata schema for individual images can be added in the same way as metadata schemas for folders.  

1. Go to **Image Metadata** and click **New Image Schema**. 

   ![06_working-with-Metadata_fig5](https://github.com/user-attachments/assets/5f392dd9-442a-4e90-95e8-50e221d651f4)  
    **Figure 5.**  Creating a Metadata Schema for Individual Images

2. Define **Property Name** and select **Data Type**. Click **Save Property**. 

   ![06_working-with-Metadata_fig6](https://github.com/user-attachments/assets/0d4f507d-67bd-4a05-ac6c-8727267d82d7)  
    **Figure 6.** Setting a Data Type in a Metadata Schema for Individual Images

# Importing Data Models for Metadata


## Importing an Image Metadata Model 
To import an image metadata model click **Import Model** under **Image Metadata** (**Figure 7**).

![06_working-with-Metadata_fig7](https://github.com/user-attachments/assets/c7ef8cd6-901b-48c3-84ed-dcac38bcd764)
**Figure 7**. Importing a Model for Image Metadata

From the pop-up window you can upload an image metadata model (**Figure 8**) or replace the current schema. You can also indicate how duplicates should be handled (**Figure 9**).

![import image metadata 2](https://github.com/rsimon/immarkus/assets/128056738/b73c9d81-0bc9-4f48-a28c-5a098253d15f)  
**Figure 8.** Importing a Metadata Model  


![import image metadata 3](https://github.com/rsimon/immarkus/assets/128056738/6456252f-9b7d-40a9-8d29-f27c4e608eb4)  
**Figure 9.** Handling Duplicate Classes during Import



When importing an image metadata model, you can choose to import from preset image metadata models (in blue on **Figure 10**) which include schemas for ‘archaeological image’, ‘artwork’, and ‘historical printed illustration’ or you can click **Upload Datamodel File** to upload your own data model.


![image import preset](https://github.com/rsimon/immarkus/assets/128056738/a3418aea-cf71-4180-9602-132aa9b87f38)  
**Figure 10.** Importing Predefined Image  Metadata Models


## Importing a Folder Metadata Model

To import a folder metadata model, click the **Import Model** button under **Folder Metadata** (in blue on **Figure 11**).

![06_working-with-Metadata_fig11](https://github.com/user-attachments/assets/75013adf-44de-40db-921c-b37adb3d826f)  
**Figure 11.** Importing a Model for Folder Metadata

The pop-up is identical to the one in **Image Metadata** (**Figures 8** and **9**) and you can select from the same options. The preset options include ‘artwork’, ‘historical printed text’, ‘journal article’, and ‘modern monograph’  (**Figure 12**).


![folder import 2](https://github.com/rsimon/immarkus/assets/128056738/1b5364b2-b7c6-4584-b4bc-656da1bcc72e)  
**Figure 12.** Importing a Preset Folder Metadata Model


# Recording Metadata

After defining your metadata schemas, you can enter metadata for folders and images in the image gallery and knowledge graph. You can also enter image metadata in the annotation mode (but not folder metadata).

## Recording Folder Metadata in the Image Gallery 

1. Click **Images** on the left sidebar to move to the image gallery. Click the three dots at the bottom right of the folder and select **Metadata**.

2. Select a schema for your metadata on the right panel and enter the metadata for the selected folder. After you are done, be sure to click **Save Metadata**. 

    ![Screenshot (191)](https://github.com/rsimon/immarkus/assets/128056738/4042f4ab-917c-468d-bb93-a9b71fff9840)  
    **Figure 13**. Recording Folder Metadata in the Image Gallery

3. For IIIF images, the embedded metadata will be retrieved automatically. You can view the folder manifest metadata in the right panel (**Figure 14**).
   
   ![06_working-with-Metadata_fig14](https://github.com/user-attachments/assets/5606a981-999e-4aa8-b460-2cfed6e09a4b)  
   **Figure 14**. Viewing the Embedded Manifest Metadata of an Imported IIIF Folder
   
   You can also edit and save metadata using your own schema (**Figure 15**).  

   ![06_working-with-Metadata_fig15](https://github.com/user-attachments/assets/84d3145b-bbd5-46cf-bbbc-b4cf528da8cd)  
   **Figure 15**. Editing the Folder Metadata of an IIIF Import with a Preset Schema

## Recording Individual Image Metadata in the Image Gallery 
1. Click the three dots on the individual image. 
2. Select a schema for your metadata and fill in the properties in the same way as for the [folder metadata](https://github.com/rsimon/immarkus/wiki/06-Working-with-Metadata#recording-folder-metadata-in-the-image-gallery).

    ![Screenshot (190)](https://github.com/rsimon/immarkus/assets/128056738/9cae6645-d1de-4903-9417-c8014532eca0)
    **Figure 16.** Recording Image Metadata in the Image Gallery   

3. For IIIF images, the resource may be structured as a manifest per canvas. Embedded metadata is automatically retrieved and can be viewed in the right panel (**Figure 17**).

   ![06_working-with-Metadata_fig17](https://github.com/user-attachments/assets/0c18e2b2-a7be-4597-9e75-69e22d7fe467)  
   **Figure 17**. Viewing the Embedded Manifest Metadata of an Imported IIIF Image
   
   You can also edit and save metadata using your own schema (**Figure 18**).  
   
   ![06_working-with-Metadata_fig18](https://github.com/user-attachments/assets/0f8e144c-1505-49ae-8007-b07e0ae1fda0)  
   **Figure 18**. Editing the Image Metadata of an IIIF Import with a Preset Schema

## Recording Metadata in the Knowledge Graph

In [Knowledge Graph Mode](https://github.com/rsimon/immarkus/wiki/07-Exploring-Data-in-Knowledge-Graph), you can modify metadata for folders and individual images for both local images and IIIF images in your workspace. 

In this mode, **subfolders** and **individual images** are represented as nodes, each distinguished by different colors.

Clicking a **subfolder** node displays its metadata in the right panel. You can modify the information directly within the panel.

![06_working-with-Metadata_fig19](https://github.com/user-attachments/assets/3b11311a-c693-40e2-8a9a-d65557ca7f5d)  
   **Figure 19**. Editing the Metadata of an Image Folder with a Preset Schema

Clicking an **image** node reveals its annotations, relations, and metadata in the right panel. You can modify the metadata information by selecting the **Metadata** tab.

![06_working-with-Metadata_fig20](https://github.com/user-attachments/assets/1473e68d-b7de-4578-87f9-a54f0a1b324d)  
   **Figure 20**. Editing the Metadata of an Individual Image with a Preset Schema

The process is the same for IIIF images.

Clicking a **subfolder** node retrieves and displays the IIIF embedded metadata. You can switch to the **My** tab to modify the metadata using your preferred schema. 

![06_working-with-Metadata_fig21](https://github.com/user-attachments/assets/3f472849-7227-4586-9279-a991160fb0d8)  
   **Figure 21**. Editing the Metadata of a IIIF Image Folder with a Preset Schema

When you click on an **image** node, annotations, relations, and metadata are shown in the right panel. You can modify the metadata by selecting the **Metadata** tab and switching to the **My** tab to apply your preferred schema. 

![06_working-with-Metadata_fig22](https://github.com/user-attachments/assets/05c66955-b30c-47fd-be5f-43280d7f19ca)  
   **Figure 22**. Editing the Metadata of an IIIF Individual Image with a Preset Schema

## Recording Metadata in Annotation Mode

You can also enter metadata for individual images in the annotation mode. Click the individual image to enter the annotation mode and select the metadata tab in the right panel (outlined in **Figure 23**). Select the schema for your metadata and fill in the properties you defined under **metadata** in the **Data Model** view. 

For IIIF images, similar to the [Folder Metadata](#Recording-Folder-Metadata-in-the-Image-Gallery) and [Individual Image Metadata](#Recording-Individual-Image-Metadata-in-the-Image-Gallery) in the overview in Image gallery, you can view embedded metadata at the manifest (folder) and canvas (image) levels, or edit it using your own schema in Annotation Mode.

![06_working-with-Metadata_fig23](https://github.com/user-attachments/assets/7f1ba8fd-70b2-42a1-ab52-a304a911d3f7)  
**Figure 23.** Recording Image Metadata in the Annotation Mode

[ ⤴️ Back to Top](#top-06)