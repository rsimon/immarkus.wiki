To add annotations to your images, click the subfolder containing the images you want to work with in the image gallery. This will open the images in the folder, and you can start annotating. 

<a id="top"></a>
# Overview

The following functionalities are available in the annotation mode (numbers correspond to those in **Figure 1**) 
1.	[Add an image](https://github.com/rsimon/immarkus/wiki/02-Importing-Images)
2.	[Bookmark](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#bookmarking-workspace-layouts) the current workspace for later retrieval, or open a previously bookmarked workspace
3.	Browse the images in the same subfolder / click arrows to display the previous or next image 
4.	Rotate image 90° to the left or to the right 
5.	Zoom in or zoom out of an image
6.	Undo/redo 
7.	Move (pan) across the image
8.	[Draw a shape](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#drawing-annotations) (select box, polygon, ellipse, or path)
9. [Copy image snippet](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#copying-a-shape-as-an-image-snippet) (exact shape or bounding box) to clipboard
10. Hide annotations
11. [Add relation](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#copying-a-shape-as-an-image-snippet) between two entities
12. [Smart tools](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#smart-tools) for selecting irregular shapes, automatically transcribing an image (or parts of it), or finding similar elements within or across images with AI models
13.	See details of the currently selected annotation 
14. List your annotations
15. Add or edit [individual image metadata](https://github.com/rsimon/immarkus/wiki/06-Working-with-Metadata)

![05_annotating-images_fig1](https://github.com/user-attachments/assets/f809ba5e-e4ed-4288-b140-ccaacf083f10)  
**Figure 1.** Workspace in Annotation Mode


# Drawing Annotations

Decide which part of the image you would like to tag and draw a shape.

1. Click the **Draw** button (#7 in **Figure 1**) and select one of the options for drawing shapes (box, polygon, ellipse, or path).
2. **Start drawing** by clicking once (do not hold down the mouse button).
3. **Completing shapes:**
    * **Box or Ellipse:** Move the mouse, then click once more to finish the shape.
    * **Polygon or Path:** Each click adds a new point. To finish, either double-click or click once on the first point to close the shape. A path can also remain open as a line.
4. **Editing shapes:**
    * **Box:** Drag a point or line to resize the box.
    * **Ellipse:** Drag a point to resize the ellipse. 
<a id="editpoint"></a>
    * **Polygon or Path:** 
        - **Add a point:** Hover over a line between two existing points; a “ghost” point will appear. Click it to add the point.
        - **Remove a point:** Click a point and press `del`. To delete multiple points, hold `shift`, `ctrl`, or `cmd` (Mac) while selecting additional points, then press `del`.
        
        ![05_annotating-images_fig2](https://github.com/user-attachments/assets/7962b1f6-6795-43ab-bff5-64de89d9dab3)  
        **Figure 2.** Adding Points Along Polygon Edges to Refine the Shape 

    * **Path only:** Click a point to display adjustment handles. Drag them to fine-tune the angle and curve.

        ![05_annotating-images_fig3](https://github.com/user-attachments/assets/a49c9a70-2405-4fdd-907d-ab50ec7d958f)  
        **Figure 3.** Fine-Tuning the Curve and Angle of a Path Shape

> If you need to move the image while you are drawing, click and keep the mouse button pressed to drag the image.
     
5. Once the shape is complete, options for **Add Tag** and **Add Note** will appear in the right panel.
    * Click **Add Tag** to [add entities and properties](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#adding-entities-and-properties-to-image-selections).  
    * Click **Add Note** to [make a note about the image](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#adding-notes).  
 
![05_annotating-images_fig4](https://github.com/user-attachments/assets/3f0d3c46-d519-406d-8610-661ceceba153)  
**Figure 4.** Adding an Annotation to the Drawn Shape

## Smart Tools

The **Smart Tools** provide advanced features that make object selection and text transcription faster, more accurate, and easier to refine. These include **Smart Scissors**, **Edge Snap**, **Auto Select**, **Auto Transcribe**, and **Visual Search**.

To open the Smart Tools menu, click the `🪄` magic wand icon in the toolbar, then choose one of the following options:

### Smart Scissors 
Trace complex or curved shapes by automatically following the edge of an object as you move the cursor.

1. Click **Smart Scissors** from the dropdown menu.
2. Click a starting point and move the cursor along the contour, the drawing line automatically follows detected edges.
3. Click to add anchor points if needed.
4. Double-click to finalize and create a polygon.
5. You can add or remove points as with a regular polygon (see [4. Editing Shapes](#editpoint) in [Drawing Annotations](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#drawing-annotations)). 

![05_annotatingimages_fig5_gif](https://github.com/user-attachments/assets/feed69fd-b772-455b-ab9d-56621c9812bb)  
**Figure 5.** Using Smart Scissors to Select a Building on a Map


### Edge Snap 
Trace straight-edged objects precisely by snapping points to contours.

1. Click **Edge Snap** from the dropdown menu.
2. Click on the starting point.
3. Continue clicking along the object’s edges to add points, each point automatically snaps to the nearest edge.
4. Double click to finalize and create a polygon.
5. You can add or remove points as with a regular polygon (see [4. Editing Shapes](#editpoint) in [Drawing Annotations](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#drawing-annotations)). 

![05_annotatingimages_fig6_gif](https://github.com/user-attachments/assets/7917cfd1-0040-46d8-8d42-4b1710b188c2)  
**Figure 6.** Using Edge Snap to Select a Building on a Map

### Auto Select 
Automatically detect and select objects, with the option for manual refinement.   

1. Click **Auto Select** from the dropdown menu.
3. Click **Select object** and wait for the detection model to load in your browser.
4. Hover over the image to preview the detected object (highlighted visually). 
5. Click on the highlighted area to confirm selection.
6. To refine the selection, click nearby points to **add** areas, or click **Remove area** and then click the regions you want to exclude. These adjustments update the object detection result. You can still manually edit the polygon afterwards.
7. Click **Done** to finalize and create a new polygon.
8. You can add or remove points as with a regular polygon.
    
![05_annotatingimages_fig7_gif](https://github.com/user-attachments/assets/44a9a034-31a8-4f94-8727-414adab67d6b)  
**Figure 7.** Using Auto Select to Select a Building on a Map

### Auto Transcribe
Automatically transcribe text from an image or a selected region. The transcribed text can be imported as an annotation note for review, comparison, revision, and translation.

1. Click **Auto Transcribe** from the dropdown menu.
2. Click **Select Service** to open the Auto Transcribe interface. The interface includes a zoomable image on the left and a service settings panel on the right.
3. In the service settings panel, select a transcription service from the dropdown list (outlined in blue in **Figure 8**). Some services require an API key or endpoint setup.
   
    ![05_annotating-images_fig8_transcribe](https://github.com/user-attachments/assets/cf871c21-fc5c-4269-94b8-3374c0a89d2d)  
    **Figure 8.** Selecting the Google Gemini Transcription Service in the Auto Transcribe Interface

    * For **vision-language models** (such as Anthropic Claude, Google Gemini, OpenAI GPT):
        * Click the **Area Selection** button (circled in blue in **Figure 8**) and select the area you want to transcribe.
        * Only the selected region will be processed.
    * For **OCR models** (such as Google vision, OCR.space): 
        * You can transcribe the **entire image** or a **selected area**. 
        * Selecting a smaller region generally improves accuracy.
    * Currently supported services include:
        * Anthropic Claude ([how to get API key](https://docs.claude.com/en/api/overview))
          * Currently supported models: Claude Opus 4.8; Claude Sonnet 4.6
        * Google Gemini ([how to get API key](https://ai.google.dev/gemini-api/docs/api-key))
          * Currently supported models: Gemini-2.0-flash; Gemini-2.5-flash; Gemini-3.1-pro-preview
        * Google Vision ([how to get API key](https://cloud.google.com/docs/authentication/api-keys))
        * HuggingFace Inference ([how to get API key](https://huggingface.co/docs/hub/en/security-tokens))
          * Currently supported models: [Qwen3-VL-8B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct); [Gemma-3-27b-it](https://huggingface.co/google/gemma-3-27b-it)
        * HuggingFace Spaces ([use your own model on HuggingFace Spaces](https://huggingface.co/docs/hub/en/spaces-overview))
        * OCR.space (no API Key required)
        * OpenAI GPT ([how to get API key](https://help.openai.com/en/articles/4936850-where-do-i-find-my-openai-api-key))
        * Kim Sino NOM (Hán Nôm OCR model developed by project [Digitizing Việt Nam](https://www.digitizingvietnam.com/en))
        * Doubao 1.5 Vision Pro via Volcano Engine ([how to get API key](https://www.volcengine.com/docs/6291/216556))

<mark> This list may change over time. Suggestions for additional models and collaboration are welcome at [infrastructurelives@kuleuven.be](mailto:infrastructurelives@kuleuven.be).</mark> 

4. Set your Endpoint and API key as required, select the image area, then click **Run Transcription** (outlined in **Figure 9**). For some services, you can choose how the text is grouped in the results, for example, merged by word, sentence, or paragraph.
    
    ![05_annotating-images_fig9_transcribe](https://github.com/user-attachments/assets/fc9f4058-9db6-45a2-b563-4e1186556e30)  
    **Figure 9.** Selecting a Region for Transcription Using the Google Gemini Transcription Service in the Auto Transcribe Interface

5. You can hover over a bounding box to preview the transcribed text.
6. A result bar appears at the bottom left (outlined in **Figure 10**), showing the number of transcribed units (bounding boxes) and further options:
    * Click on the 🗑️ icon to discard the transcription and try another service.
    * Click on **Import to IMMARKUS** to import the transcription as a note.

    ![05_annotating-images_fig10_transcribe](https://github.com/user-attachments/assets/c1fefe14-e28b-4dbe-a070-7978297935a6)  
    **Figure 10.** Hovering over the Bounding Box of the Selected Region to Preview the Transcription in the Auto Transcribe Interface

7. After importing, the transcribed regions appear as bounding box annotations on the image.
8. Click a bounding box of the transcribed area to view the text in the right panel as an editable note.
     * The top-right corner displays the model used for transcription (underlined in **Figure 11**).
    * The bottom-right corner gives you further options to:
        * **Adjust font size:** Click the font size icon (outlined in blue in **Figure 11**) to switch between three font sizes.
        * **Show Translation:** Click the language icon (outlined in yellow in **Figure 11**) to select a translation service and target language. The translated text can be copied to your clipboard giving you the option to copy it into another note. You can create multiple notes for original and edited transcriptions with various models and for original and edited translations with various models.
            * Supported translation service models:
                * Google Gemini
                * HuggingFace (Qwen 7B)
                * HuggingFace (Qwen 32B)
                * HuggingFace (Llama Maverick)
                * HuggingFace (Google Gemma)
                * Volcano Engine
            * Supported target languages: Chinese (Simplified/Traditional); Dutch; English; French; German; Greek; Italian; Japanese; Korean; Latin; Portugese; Spanish; Vietnamese (note: at this point languages have to be specified; more can be added upon request)
        * **Clear note:** Remove the text content if needed.
    * The transcription is imported as a note, but, as with all such notes, you can also **add a tag** to it. For more information, see [Adding a Tag](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#adding-entities-and-properties-to-image-selections) and [Adding a Note](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#adding-a-note).
        
    
    ![05_annotating-images_fig11_transcribe](https://github.com/user-attachments/assets/f0c99755-5ba3-470c-975e-9c3b6f3c05f4)  
    **Figure 11.** Viewing the Auto Transcribed Text of the Selected Image Region in Annotation Mode 
    
    ![05_annotating-images_fig12_transcribe](https://github.com/user-attachments/assets/fd14a57e-5a4e-47ce-b347-bb6eb557cbdc)  
    **Figure 12.** Viewing the Auto Translated English Text (Outlined in Blue) of the Transcribed Image Region in Annotation Mode

9. Click **Save** to apply your edits.
10. Click **Delete Annotation** to remove the transcription and its bounding box.

### Visual Search
After indexing your images with one of the provided segmentation models, you can use an existing annotation to search for similar elements within the same image or across images in the current workspace or working folder. The search results can be imported as new annotations. You can also browse the indexed patches for each individual image in the Image Gallery and annotate all or selected regions from there.

**To index your images:**
1. Click **Settings** in the menu bar.
2. Select **Visual Search**.
3. Select one of the segmentation models for indexing in **Advanced Options**:
    * **[fastsam-s](https://huggingface.co/qualcomm/FastSam-S)**: A fast and lightweight model for general object segmentation. This model produces many results.
    * **yolo8_shapes_only**: A fine-tuned YOLOv8 model for detecting and segmenting building shapes within city walls. This model is optimized for historical maps in Chinese local gazetteers. This model produces fewer, more targeted detection results. The model is contributed by [@Liu Xinran](https://github.com/Liu-Xinran6).

If you would like to add your own fine-tuned models, please get in touch.

4. Click **Start indexing … images**. The indexing runs directly in the browser and does not upload your images to external services. This step is required only once per working folder per device. Images may be skipped if server access for IIIF images takes too long; indexing results are shown in Settings. 

![05_fig13_new](https://github.com/user-attachments/assets/fae7de30-ad25-4c59-a387-99edec333360)  
**Figure 13.** Indexing Images for Visual Search in Settings

![05_fig14_new](https://github.com/user-attachments/assets/27f6a9e4-1f16-4c87-a680-e67d4b793883)  
**Figure 14.** Successful Indexing of Images for Visual Search in Settings

To create a new index, first delete the existing index from Settings, and follow the four steps above.

**To perform a visual search:**
1. Go to **Workspace**.
2. Click **Smart Tools `🪄`** > **Visual Search**.
3. Create or select an annotated shape in an image.
4. Click **Search Inside mages**. 
5. Select the search scope: **Currently Open Images** to search within workspace images, or **All Images** to search across the entire working folder. You can also search by image file name and select specific images to customize the search scope. The similarity score is shown at the bottom left of each result. Click a search result to view it in the original image.

![05_fig15_new](https://github.com/user-attachments/assets/2feafe94-5538-4151-9068-734274cfcbb7)  
**Figure 15.** Selecting an Annotated Shape and Searching for Similar Elements in Workspace, Working Folder Images, or a Customized Scope Defined by Searching Image File Names

6. Select one or multiple search results and click **Import...Annotations**. The imported annotations inherit the entity class and properties of the example annotation, which you can edit afterwards as needed.

![05_fig16_new](https://github.com/user-attachments/assets/ec457f87-6c50-44f1-9c4a-382dcff35b20)  
**Figure 16.** Importing 3 Visual Search Results into a Workspace Image as New Annotations

**To inspect indexed patches:**

1. Go to **Image Gallery**.
2. Click the three dots in the lower right corner of an image thumbnail to open the image options.
3. Click **Inspect Indexed Patches** to view the indexed patches of the image.

![05_fig17_new](https://github.com/user-attachments/assets/0238c8ff-4384-41ec-869b-bdf81616d989)  
**Figure 17.** Inspecting Indexed Patches in an Image

4. You can click to select one or more patches in the image to import them as annotation shapes. Or click **Select All** and click again to deselect any patches you do not want to include.
5. Go to **Annotation Mode** to select the imported patches and add a tag or note to them, or batch-tag entities of the same class by following the steps in [Batch-tagging Entities of the Same Class](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#batch-tagging-entities-of-the-same-class).

![05_fig18_new](https://github.com/user-attachments/assets/54b3bbc6-0a74-44e3-a2a2-d32602199173)  
**Figure 18.** Batch-tagging Annotations from Indexed Patches

## Merging or Subtracting Shapes

You can merge multiple shapes into one or subtract one shape from another to draw more complex regions.

**To merge shapes:**
1. Click the move button (#6 in **Figure 1**) to exit the drawing mode.
2. Select the first shape you want to merge.
3. Hold `ctrl` or `shift`（`cmd` on Mac）and select the additional shape(s) to merge.
4. Click **Merge** in the right panel. The tags and notes from all selected shapes will be combined, with tags preserved and notes concatenated in the order of selection.
5. You can fine-tune the merged area by dragging points on the new polygon.
6. Made a mistake? Click the **Undo** button (#5 in **Figure 1**) to revert to the original individual annotations.

  
![05_fig19_new-ezgif com-video-to-gif-converter (4)](https://github.com/user-attachments/assets/0c25ae3c-46bd-43e1-996c-85c586470beb)  
**Figure 19.** Selecting Two Shapes to Merge into One

**To subtract one shape from another:**

This feature works not only for creating donut-shaped areas but also for trimming unwanted parts from existing shapes.
1. Select the base shape (usually the larger area you want to keep).
2. Hold `ctrl`（`cmd` on Mac）and select the shape you want to subtract.
3. Click **Subtract** in the right panel. Make sure to select the shapes in the correct order - only the data from the <u>first</u> selected shape will be preserved.

![05_annotatingimages_fig20_subtract-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/b0c9e49a-5293-4c46-84a6-352e16691123)  
**Figure 20.** Drawing a City Wall Shape by Subtracting an Area from the Base Area Using the Subtract Feature

## Duplicating Annotations for Reuse

You can duplicate an existing annotation to reuse its entity class, properties or the drawn shape for a new annotation. 

1. Select an existing annotation.
2. Click **List** on the menu bar.
3. Click **Duplicate this annotation** icon at the bottom of the annotation card.
4. The duplicated annotation will appear in the list and on the image. You can then move or edit its shape, entity class, or properties as needed.

    ![05_annotating-images_fig21_new](https://github.com/user-attachments/assets/75241ddf-32f0-45bd-8f43-67725337024b)  
    **Figure 21.** Duplicating an Inscription Region of a Stele Rubbing to Reuse the Drawn Shape for a New Annotation

## Copying a Shape as an Image Snippet

You can copy any drawn shape as an image snippet and paste it directly from your local clipboard into other applications.

**To copy a shape:**

1. Select the shape you want to copy.
2. Click the **Copy Shape** button (#8 in **Figure 1**) in the toolbar or press `ctrl + C` (`cmd + C` on Mac).
3. Only one shape can be copied at a time.
4. Paste the copied image into your desired application (e.g., PowerPoint, Word, or image editor).

You can choose between two copy modes on the toolbar:

- **Copy Exact Shape:** Copies only the visible area within the shape boundary.

    ![05_annotating-images_fig22_new_jpg](https://github.com/user-attachments/assets/f340ef18-7f76-4cbc-bc31-a6b24525072c)  
    **Figure 22.** Pasting from “Copy Exact Shape” to a Word Document

- **Copy Bounding Box:** Copies the full rectangular region enclosing the shape.

    ![05_annotating-images_fig23_new_jpg](https://github.com/user-attachments/assets/e609ebf6-a786-485e-b901-dee4b17d4fa7)  
    **Figure 23.** Pasting from “Copy Bounding Box” to a Word Document

# Adding Entities and Properties to Image Selections

After [drawing a shape](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#drawing-annotations), click the **Add Tag** button to add an entity class to your selection. You can either select an existing class or create a new one. Then, fill in the property fields to complete the annotation.

![05_annotating-images_fig24](https://github.com/user-attachments/assets/1f6692a8-5407-4edc-9030-ef89fd91ffb3)  
**Figure 24.** Adding an Entity Class to an Image Selection  

<img src="https://github.com/user-attachments/assets/d2184921-5798-4688-9949-ddca13463126" alt="05_annotating-images_fig16" width="800">  

**Figure 25.** Filling in Property Values for the Selection

## Batch-tagging Entities of the Same Class

If you have multiple shapes that you want to tag with the same entity class, you can batch-tag them.

1. Multi-select the shapes by holding `ctrl` (`cmd` on Mac) on your keyboard.
2. Click **Add Tag** in the right panel. 
3. Select or create the entity class for the selected shapes.
4. The same entity class will be assigned to all selected shapes.
5. You can then edit the properties of each entity as needed.  
  
  ![05_annotatingimages_fig26_batchtagging-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/85baeb2f-b565-4c40-95f1-0057298d964e)  
  **Figure 26.** Batch-Tagging Farmhouse Entities on a Map

## Creating New Entities and Properties in Annotation Mode

If you have not yet defined a data model or if you would like to create a new entity class for your selection, click **Create New Entity Class** (outlined in **Figure 27**). The new class will be automatically added to the data model.
  
  <img src="https://github.com/user-attachments/assets/3c7b5c3e-dab3-46dd-8c1d-cb370e94468a" alt="05_annotating-images_fig18" width="600">  
  
  **Figure 27.** Creating a New Entity Class in Annotation Mode


The workflow for creating entities and properties follows the same steps as in [Data Model Mode](https://github.com/rsimon/immarkus/wiki/04-Designing-a-Data-Model#Creating-Entities-and-Properties-in-the-Data-Model-Mode):

1. **Define the Entity Class**: Name the entity and set a Display Name (e.g., "gate tower").
2. **Create Parent-Child Hierarchy**: To make your entity class a child of an existing class, type the parent class name in the **Parent Class** field (e.g. "obj_part").
3. Once you have defined your new entity class as a child class, the properties of its parent class will appear in the entity preview (outlined in **Figure 28**). You can read more about inherited properties [here](https://github.com/rsimon/immarkus/wiki/04-Designing-a-Data-Model#inherited-properties).
4. Optionally, add an **Entity Class Description** to explain its use.  
5. **Add/edit the properties**: Click the drop down menu at the bottom and click **Add Property** (circled in **Figure 28**) to open the property editor (**Figure 28**).

    ![05_annotating-images_fig28](https://github.com/user-attachments/assets/279737ff-2683-49ec-9131-befb110933c2)    
    **Figure 28.** Creating Entities and Properties

    ![05_annotating-images_fig29](https://github.com/user-attachments/assets/92287ca1-02dd-4dad-9c8b-f6d7e3a07720)  
    **Figure 29.** Adding Properties

   1. Define the **Property Name**.
   2. Select a data type from the drop-down menu. Click here for [Property Options](https://github.com/rsimon/immarkus/wiki/04-Designing-a-Data-Model#property-options). You can also add a description of the property in **Property Description**.

      ![05_annotating-images_fig30](https://github.com/rsimon/immarkus/assets/160752064/ab407e36-688d-4636-afa3-1362a034bdc6)  
      **Figure 30.** Selecting a Data Type

    3. After adding each property, click **Save Property**. 

6. When all properties are added, click **Save Entity Class**.

## Recording Colors in Annotations

Color is an important visual attribute that can be captured and standardized in annotations. In IMMARKUS, colors are recorded in HEX format using the Color property type.

With the built-in color picker, you can easily select and save color values for your annotations.

1. In the property editor, type a name for your property (e.g., "color") and select the Color data type. 
2. Click **Save Property** to confirm.

    ![05_annotating-images_fig31](https://github.com/user-attachments/assets/6b9c6e9b-3d12-4313-8624-5bddce0b6ad2)  
    **Figure 31.** Adding a Color Property for an Entity Class

3. After drawing a shape and assigning its entity class, click the color picker (outlined in **Figure 32**) icon to select a color directly from the image.
    ![05_annotating-images_fig32](https://github.com/user-attachments/assets/c77958c4-8619-450e-9bb9-d34741dcbf4c)  
    **Figure 32.** Clicking the Color Picker Icon to Record Color for an Tagged Entity

4. The selected color value will be saved automatically in HEX format (e.g., #FFFFFF for white).
    ![05_annotating-images_fig33](https://github.com/user-attachments/assets/c5b118e6-b9a8-487f-a241-59a825f63159)  
    **Figure 33.** Recording Multiple Colors of a Depicted Temple on a Map

5. Alternatively, you can manually enter a HEX color code if you already know the value.


## Using External Authorities in Annotations

Using the External Authority property type allows you to associate an entity class with one or more external authority services. You can add multiple authorities per field, and multiple fields per entity class. 

1. In the property editor, type a name for your property ("place ID" in **Figure 34**) and select the External Authority data type.

    ![Screenshot (491)](https://github.com/rsimon/immarkus/assets/128056738/8b581e78-bb41-42d5-9664-ebae050103b4)  
    **Figure 34.** Available Options for External Authorities

2. As you fill in properties for the annotated entity, the external authority popup displays a search field and the authority service result page below it.  

3. Click the `↗` expand icon on the right side of the search field to open the current authority search in a new browser tab. 

4. To add an id paste the relevant information from the external authority in the corresponding field of the schema.
    
    <img src="https://github.com/rsimon/immarkus/assets/160752064/517a056d-fef7-42be-813d-7c56c9d0c458" alt="05_annotating-images_fig33" width="600">  
   
    **Figure 35.** TGAZ Result of "Guangchang County" 

# Adding a Note

You can add a note to a selected part of your image. This is useful if you want to make a note about the image for future use, but do not want to include that information in the annotations. Notes can also be used to transcribe and translate text in images as described in [Auto Transcribe](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#auto-transcribe). 

1. Select a part of your image and [draw a shape](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#drawing-annotations). 
You will see the **Add Tag** and **Add Note** buttons in the panel on the right. 

    ![05_annotating-images_fig36](https://github.com/user-attachments/assets/d1f426ed-56e7-465f-892a-15e9e8b2ebee)  
    **Figure 36.** Adding a Note to a Selected Image Part

2. Click **Add Note**. Be sure to click **Save** after typing your note.

3. You can also add a note to any image selection that you have already annotated. Select the annotation, and then scroll down the right panel to the bottom and click the **Add Note** button (outlined in **Figure 37**). This is useful if you want to add a note unrelated to existing properties or want to add extra information for future reference.

    ![05_annotating-images_fig37](https://github.com/user-attachments/assets/85024ddb-a133-4dae-9c0c-736961ebd59b)  
    **Figure 37.** Adding a Note to a Selection of an Image with an Existing Tag

4. You can adjust the note font size by clicking the font size icon. Each click toggles between three available font sizes.

5. You can translate the note by clicking the language icon. Select a translation service and target language. The translated text can be copied to your clipboard and then added as a supplemental note. For more information, see [Auto Transcribe](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#auto-transcribe).

# Adding Relationships between Entities

You can define connections between two annotations either in the same image or in two distinct images by creating a **Relationship** in the annotation mode.

1. Select the source entity you want to establish a relationship from.

2. Click **Relation** in the upper menu bar.

    ![05_annotating-images_fig38](https://github.com/user-attachments/assets/ef0d6291-31eb-445b-a2f6-dc7e53f9ed0d)  
    **Figure 38.** Selecting the Source Annotation in a Relationship

3. Select the target entity.

    ![05_annotating-images_fig39](https://github.com/user-attachments/assets/be6ed08d-2daa-47f7-b8e7-7552e0a63231)  
    **Figure 39.** Selecting the Target Annotation in a Relationship

4. Choose from existing relationships, or click **Create New Type** to define a new relationship.

    ![05_annotating-images_fig40](https://github.com/user-attachments/assets/5da2a35b-1848-4a9e-a13f-c9fdafc52c71)    
    **Figure 40.** Defining the Relationship Type between the Selected Annotations

5. To create a new relationship type, enter the relationship name, specify if it is directed, and set restrictions for source and/or target entity classes if desired.

    ![05_annotating-images_fig41](https://github.com/user-attachments/assets/f09c400f-a7c7-4f70-b7cc-be7b3fc7d002)    
    **Figure 41.** Creating a New Relationship Type in **Annotation Mode**

# Annotating Multiple Images Simultaneously

You can annotate multiple images side by side. 

**To add an image to the current workspace in Annotation Mode:**

1. Click **Add Image** (outlined in **Figure 42**). You can search by image title or select an image from the dropdown list.
2. Hover over a thumbnail in the dropdown list to view an enlarged preview.
3. Click a thumbnail to add the image to the current workspace.
4. You can drag and drop windows to move them around and modify the layout.

![05_annotating-images_fig42](https://github.com/user-attachments/assets/d877c9b1-f185-48d7-a819-35ff7f27d362)    
**Figure 42.** Adding an Image to the Current Workspace for Simultaneous Annotation

You can also send image(s) to workspace from the **Image Gallery**.

**To send an image to workspace from the Image Gallery:**

1. Click the three dots in the lower right corner to open the image options.
2. Select **Add to Workspace**. The image will be added to the current workspace.

![05_annotating-images_fig43](https://github.com/user-attachments/assets/4ff03a3a-cb4e-4eee-9024-dd37898bfb1b)    
**Figure 43.** Adding an Image to the Current Workspace from the Image Gallery

Images can also be sent to the workspace from the **[Knowledge Graph](https://github.com/rsimon/immarkus/wiki/07-Exploring-Data-in-Knowledge-Graph#fetching-graph-search-result-to-workspace)**. See adding images from [Entity Class Nodes](https://github.com/rsimon/immarkus/wiki/07-Exploring-Data-in-Knowledge-Graph#entity-class-nodes) and [Image Nodes](https://github.com/rsimon/immarkus/wiki/07-Exploring-Data-in-Knowledge-Graph#image-nodes), and [Fetching Graph Search Results to Workspace](https://github.com/rsimon/immarkus/wiki/07-Exploring-Data-in-Knowledge-Graph#fetching-graph-search-result-to-workspace).

# Bookmarking Image Groups in Workspace

You can bookmark a group of images in your workspace so you can return to the collection of images later.

1. Click the **Bookmark** icon in the menu bar.
2. Click **Save Bookmark**.
3. Enter a name for the bookmark and click **Save**.

    ![05_annotating-images_fig44](https://github.com/user-attachments/assets/62761c95-c752-4dd4-a592-77b9f93ecd71)  
    **Figure 44.** Bookmarking Current Image Group in the Workspace

4. To reopen a saved bookmark, click the **Bookmark** icon and select it from the dropdown list.
5. You can update an existing bookmark after adding or removing images from the workspace. Click the **Bookmark** icon and select **Save Bookmark**. In the dialog, select the bookmark you want to update and click **Save** to overwrite it with the current image group.

    ![05_annotating-images_fig45](https://github.com/user-attachments/assets/03806683-b2a6-4110-a1fa-19bd4fb46178)    
    **Figure 45.** Reopening and Updating an Existing Bookmark in the Workspace

6. Unbookmarked image groups are cleared from the workspace when you open a new image or refresh the page. Bookmarked groups remain until you delete the bookmark.
    

# Comparing Annotations Side by Side

You can compare multiple annotations directly in annotation mode to review their tags and notes in parallel.

1. Select the first shape you want to compare.
2. Hold `ctrl` or `shift`（`cmd` on Mac）and select the additional shape(s) for comparison.
3. Click **Compare** (outlined in **Figure 46**) in the right panel. 
4. The selected annotations will appear in a side-by-side comparison view, where you can examine their tags and notes in parallel.
5. You can edit, add, or update tags and notes directly within the comparison interface, then click **Save** to apply your changes.
* You can also compare annotations across different images.

![05_annotating-images_fig46_across](https://github.com/user-attachments/assets/5ae0e8aa-10d2-4086-9f13-b13f6ca1ec94)  
**Figure 46.** Selecting Annotations for Comparison

![05_annotating-images_fig47_across](https://github.com/user-attachments/assets/b86d450b-ce38-4dc2-bf3d-b2b78b86176c)  
**Figure 47.** Side-by-Side Comparison of Tags for Two Selected Annotations across Different Images

![05_annotating-images_fig48_new](https://github.com/user-attachments/assets/6132729d-89cd-49d3-ac29-43e985181f96)  
**Figure 48.** Side-by-Side Comparison of Auto Transcribe Results for Two Services for the Same Text

# Listing and Filtering Annotations and Relations

In annotation mode, you can view all annotated entities and defined relationships in the **List** view of the right panel. 

You can filter the list based on **Entity Classes** or **Relationship Types**.  

![05-fig48-new](https://github.com/user-attachments/assets/32f20758-a3df-4492-b219-33eada214ee5)  
**Figure 49.** Navigating All Annotations and Relations in the **List** View

You can filter to show only annotation cards without an entity, then select all and batch-tag them with a same entity class. For more information, see [Batch-tagging Entities of the Same Class](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#batch-tagging-entities-of-the-same-class).

Alternatively, you can select or deselect multiple annotation cards individually by holding `⊞ Win` (or `Cmd` on Mac) while clicking each card.

![05-fig50-new](https://github.com/user-attachments/assets/dca580f0-9bb2-43cf-bda9-4b219dbdc34d)  
**Figure 50.** Selecting All Annotation Cards without an Entity for Batch-Tagging

You can sort the annotation cards by ascending and descending chronological order of their creation and the alphabetical order of entity names, or you can customize the order by dragging the cards. 

If you adjust the annotation order under **custom order**, the annotations in the exported JSON file will be arranged according to the new sequence.

![05-fig51](https://github.com/user-attachments/assets/75c53199-c8d0-4dc5-8b38-64cf0e6ced99)    
**Figure 51.** Dragging Annotation Cards in the **List** View to Change the Order

You can click the source or target thumbnail in the **List** view to locate the annotation in the image.

![05_annotating-images_fig52](https://github.com/user-attachments/assets/637a643a-deda-4b9e-83c7-5eabcad95a2f)  
**Figure 52.** Locating the Annotation in the Image for the Source Entity in the Selected Relationship "close_to"

# Editing Existing Annotations and Relations

## Editing in Selection View

You can view or edit an existing annotation by clicking the drawn shape in the image. This will switch the right panel to the **Selection** view, where you can see the annotation card with its tagged entity class(es) and property values. You can then edit the property values, add a tag or note, or delete the selected annotation.

To edit the properties of the entity class for the selected annotation (which applies to all entities within the same class), click the `⚙` gear icon (circled in **Figure 53**) at the top right of the annotation card. The workflow for modifying entity class properties is the same as for [Adding Entities and Properties to Image Selections](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#Creating-New-Entities-and-Properties-in-Annotation-Mode) and [Data Model Mode](https://github.com/rsimon/immarkus/wiki/04-Designing-a-Data-Model). 

![05_annotating-images_fig53](https://github.com/user-attachments/assets/d63b0acd-4496-43e1-b7c1-e1858bec6be2)  
**Figure 53.** Navigating an Annotation in Selection View

## Editing in List View

In the **List** view of the right panel, you can click the `✏️` pencil icon at the bottom right of an annotation card to modify its property values or delete it.

![05_annotating-images_fig54](https://github.com/user-attachments/assets/b9ddc9d3-a42e-4ea2-8921-09d98e242878)  
**Figure 54.** Modifying an Annotation in **Annotation Mode**

For annotated entities connected by relationships, you can click the `✏️` pencil icon to modify the relationship type or delete it.

![05_annotating-images_fig55](https://github.com/user-attachments/assets/6233da54-b0f6-4d49-9e1b-7ffd43be9f56)    
**Figure 55.** Modifying a Relationship in **Annotation Mode**

[ ⤴️ Back to Top](#top)


