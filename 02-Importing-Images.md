IMMARKUS stores annotations locally and works best with **Chrome** or **Edge** on the desktop. You can also access and work with IMMARKUS on these browsers on newer mobile devices. Because it relies on an experimental browser feature, not all browsers are currently supported (see [browser compatibility table](https://developer.mozilla.org/en-US/docs/Web/API/Window/showDirectoryPicker#browser_compatibility)).

1. To start working with images in IMMARKUS, create or locate a folder with JPEG or PNG files on your computer. If you prefer to work with IIIF images, select or create a folder within which to import IIIF Manifests.

    **NOTE:** IMMARKUS stores data directly on your device. We recommend that you work with a copy of your work folder, and make regular backups of your files to avoid the loss of data.

2. Go to IMMARKUS [immarkus.xmarkus.org](https://immarkus.xmarkus.org/)

3. Click **Open New Folder** and select the folder that contains your images or the folder designated for annotating IIIF images.  

<img width="552" height="356" alt="Screenshot 2025-10-22 at 22 02 10" src="https://github.com/user-attachments/assets/3fcc82b9-574f-46e3-a74a-786430fc2c26">

**Figure 1.** The IMMARKUS Main Page [immarkus.xmarkus.org](https://immarkus.xmarkus.org/)


If you have already used IMMARKUS, the folder with which you last worked will be displayed next to **Open New Folder** (in **Figure 1** above, the folder "prefectural maps") 

4. You will see a popup window asking "Let site edit files?" Click **Edit files** to allow IMMARKUS to edit the files in the selected folder. 

>If images in IMMARKUS load slowly or fail to appear, your browser cache is likely full. Clearing the cache often resolves this issue.  
>To clear your browser cache:  
>On **Chrome**: Go to **⋮** > **Settings** > **Privacy and security** > **Delete browsing data** → Select **Cached images and files** > Click **Delete data** , then restart the browser.   
>On **Edge**: Go to **···** > **Settings** > **Privacy and security** > **Clear browsing data** → Select **Cached images and files** > Click **Clear now**, then restart the browser. 

>If IMMARKUS shows a blank screen when opening images, hardware acceleration is likely disabled in your browser.  
>To enable hardware acceleration:  
>On **Chrome**: Go to **⋮** > **Settings** > **System** → Toggle on **Use hardware acceleration when available** then click **Relaunch** to restart Chrome.  
>On **Edge**: Go to **···** > **Settings** > **System and performance** → Click **System** → Toggle on **Use graphics acceleration when available**, then restart the browser.  

## Working with IIIF Sources

IMMARKUS supports importing from [IIIF (International Image Interoperability Framework)](https://iiif.io/get-started/how-iiif-works/) Presentation Manifests, allowing you to bring images (whether organized in a folder structure or as individual canvases) and their associated metadata from IIIF-compliant collections directly into your workspace. Working with IIIF resources provides several key advantages:

* **efficient image access and handling**: Access high-resolution images, their metadata, and prior annotations remotely, reducing reliance on local storage. You can view scalable images at various zoom levels without downloading large files and manipulate them directly from the source.

* **the integration of sources from multiple collections**: IIIF enables users to integrate images, metadata, and prior annotations from different collections globally as they all adopt a shared, interoperable standard.

You can create and save annotations, relationships, and other content added to imported IIIF canvases to your local storage, keeping full control over your work. 

**Want to learn more about IIIF?**  
➡️Visit [Why IIIF?](https://iiif.io/get-started/why-iiif/#:~:text=IIIF%20is%20a%20set%20of%20open%20standards%20for,backed%20by%20a%20consortium%20of%20leading%20cultural%20institutions)  

**Looking for more IIIF resources and tips?**  
➡️Explore [Navigating the IIIF Landscape: A Guide to Finding Images & Manifests](https://liiive.now/blog/2025-02-navigating-the-iiif-landscape/)

**Need quick help working with IIIF resources in IMMARKUS?**  
➡️Check out [Troubleshooting IIIF Manifest Imports](https://github.com/rsimon/immarkus/wiki/Troubleshooting-IIIF-Manifest-Imports)


### Importing IIIF Manifests
Click **Import IIIF** and paste the URL to a **IIIF Presentation Manifest** into the dialogue box.

![02_importing-images_fig2](https://github.com/user-attachments/assets/1d40a61e-bbb7-4bd6-91b2-ba91955bdda7)  
**Figure 2.** Pasting IIIF Manifest URL to Import

The imported IIIF folders or canvases will have a IIIF icon displayed on their thumbnails (outlined in blue in **Figure 3**). 

![02_importing-images_fig3](https://github.com/user-attachments/assets/5f7eb2ca-dcf3-43b9-b236-45f1292b239b)  
**Figure 3.** IIIF Icons Shown on the Thumbnails of Imported Folders and Canvases

You can work with IIIF canvases in the same way as with local images.

### IIIF Import Support
* **Importing the same manifest multiple times:** The same IIIF manifest can be imported multiple times if it is placed in different subfolders.

* **Table of contents:** If a manifest includes subfolders in its table of contents, they are shown as subfolders in the annotation interface, as nodes in the knowledge graph, and their paths are preserved in the image metadata export.

  ![02-importing-images_fig4](https://github.com/user-attachments/assets/d1efbdfb-99e9-4749-86c9-a72dc827a6cd)   
  **Figure 4.** IIIF Subfolder Structure Shown in IMMARKUS Table View (Right) Reflecting the Same Hierarchy as in the Source (Left)

* **Annotation handling:**  When a IIIF manifest includes annotations, IMMARKUS can import:
    - Annotations embedded directly in a manifest
    - Annotations referenced through [external annotation pages](https://iiif.io/api/cookbook/recipe/0269-embedded-or-referenced-annotations/)
    - Annotations referenced from an external [Annotation Collection](https://iiif.io/api/cookbook/recipe/0309-annotation-collection/)

## Image Size
Limit your local image size to 10 MB to ensure IMMARKUS can open them. If you are working with images above 10 MB, we recommend converting them to lower-resolution images for your work in IMMARKUS. 

## Subfolder Organization 
In IMMARKUS it is possible to upload one folder with several subfolders and apply the same data and metadata models to subfolders. We recommend organizing images into subfolders according to shared features (e.g. they belong to the same publication or collection). If you have images from different sources (**Figure 4**) consider storing those from the same source together. You can then fill in the shared bibliographic information for all images in the same subfolder in the [subfolder metadata](https://github.com/rsimon/immarkus/wiki/06-Working-with-Metadata). The subfolder structure will be visible in the .XLSX export of annotations.

<img width="1100" alt="SUBFOLDERS" src="https://github.com/rsimon/immarkus/assets/128056738/a9fabd17-2042-48b7-ac57-7c9b2ddc1bab">

**Figure 5.** Creating Multiple Subfolders by Topic (Left) and Subfolders for Each Source (Center)

Folders can have several levels of subfolders, as shown in **Figure 4**, the top folder is named after the theme of the main project (i.e. cartographic ethnography) and contains the data model .JSON file (_immarkus.model.json) that applies to all image files in this folder. The subfolders at the next level are named after sub-themes (i.e. maritime frontier, northern frontier, and southwestern frontier). You can store different metadata information at each level of the subfolder structure if needed. At the next level subfolders are divided by the source title (i.e. sanzhen tushuo_painted_atlas_juan 2) and contain images intended for annotation. At this level you could, for example, store the bibliographic information for the source, which could be applied to all the images in this subfolder (**Figure 4**).

![02_importing-images_fig6](https://github.com/user-attachments/assets/4b8539f2-17b6-40e7-997f-7feb2fda8921)  
**Figure 6.** Subfolder Organization in IMMARKUS  

![02_importing-images_fig7](https://github.com/user-attachments/assets/3e2bebbf-7873-443c-b3d5-06bce080e6f5)  
**Figure 7.** Subfolder Metadata

## Folder Size

To ensure optimal performance, keep your projects manageable. Limit the number of subfolders and limit the number of images in your subfolders to roughly 100, with a recommended maximum size of 10 MB per image (see [Image Size](https://github.com/rsimon/immarkus/wiki/02-Importing-Images#image-size) above). Keep in mind that metadata models can be exported and reused (see [Importing Metadata Models](https://github.com/rsimon/immarkus/wiki/06-Working-with-Metadata#importing-data-models-for-metadata)).

## Merging Folders into a Consolidated Project

You can merge two or more folders into a single consolidated project. To do this, copy the subfolders you wish to combine into one main folder (the consolidated project folder) on your computer, and then open that folder in IMMARKUS.

For IIIF manifests, which are stored locally as JSON files, simply copy the relevant files into one folder on your computer and open that folder in IMMARKUS.

![02_importing-images_fig8](https://github.com/user-attachments/assets/85a8fdea-1c69-498f-a5bb-63410077fb39)  
**Figure 8.** Merging Image Folders into One Consolidated Project Folder

>**Note:** IMMARKUS does **not** automatically merge data models from different subfolders. When working with consolidated project folders, you need to manually merge and import the data model you intend to use for the project.

>See [Importing an Entity Class Model](https://github.com/rsimon/immarkus/wiki/04-Designing-a-Data-Model#importing-an-entity-class-model) and [Importing Data Models for Metadata](https://github.com/rsimon/immarkus/wiki/06-Working-with-Metadata#importing-data-models-for-metadata) for detailed instructions.

>For more information on combining data models, refer to [Merging Data Models from Different Projects](https://github.com/rsimon/immarkus/wiki/07-Exploring-Data-in-Knowledge-Graph#merging-data-models-from-different-projects).