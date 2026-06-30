Here are some of the highlights of what IMMARKUS offers.

## Working with IIIF Manifests

IMMARKUS supports importing IIIF manifests, enabling users to access and annotate images from diverse collections. By leveraging IIIF’s high-resolution image streaming, users can work with detailed zoomable images without the need for large local storage. IMMARKUS can also import metadata and annotations through IIIF.

![01_overview_fig1](https://github.com/user-attachments/assets/156ecd43-c99b-463f-86d4-76f4e8ea4470)  
**Figure 1.** Importing a IIIF Manifest in IMMARKUS

* Read more about [Working with IIIF Sources](02-Importing-Images#working-with-iiif-sources)

## Multi-Window Zoomable Image Annotation

IMMARKUS provides a zoomable view to support the annotation and analysis of regions of all sizes, and tools for creating __rectangle__, __polygon__, __circle/ellipse__, and __path__ as well as __smart AI-assisted__ selections. The multi-window workspace allows you to open a collection of images to annotate and compare them side-by-side. You can also bookmark a collection of images in workspace so that you can easily retrieve image groups to be examined together later.


![01_overview_fig2](https://github.com/user-attachments/assets/a119d425-db2f-4576-932e-d32a59fbbbf1)
**Figure 2.** Multi-Window Zoomable Image Annotation in IMMARKUS

* Read more about [Annotating Multiple Images Simultaneously](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#annotating-multiple-images-simultaneously) and [Bookmarking Image Groups in Workspace](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#bookmarking-image-groups-in-workspace)


## AI-Powered Smart Selection and Auto Transcription

IMMARKUS supports AI-powered object selection and text transcription to make annotation easier, faster, more flexible, and perhaps more creative.

The AI model automatically detects objects in an image and allows you to refine, merge, or subtract from automatic selections to create complex shapes. You can also copy selected image regions to the clipboard.

![01_overview_fig3](https://github.com/user-attachments/assets/8b378380-7f5a-40f3-8665-0ef46324c5e4)  
**Figure 3.** Selecting a Figure with Smart Selection in IMMARKUS (Image: 清陳士倌聖帝明王善端錄（唐後周）　冊　唐太宗九。國立故宮博物院，台北，CC BY 4.0 @ www.npm.gov.tw)

For text in images, you can choose from commercial or open AI models, or add your own, to transcribe and translate text in multiple languages.

![01_overview_fig4](https://github.com/user-attachments/assets/7d330f5f-4b5d-4322-94ba-0904b591d01d)  
**Figure 4.** Auto-transcribing Text from an Image Using an AI Model in IMMARKUS (Image: 清陳士倌聖帝明王善端錄（唐後周）　冊　唐太宗九。國立故宮博物院，台北，CC BY 4.0 @ www.npm.gov.tw)

* Read more about [Smart Tools](05-Annotating-Images#smart-tools)

## Visual Search for Similar Elements within and across Images

In 2026 we added visual search to IMMARKUS to assist with the detection of similar elements within the same image or across images in your workspace and working folder. After a one-time local indexing of your images, you can use an existing annotation as a reference to automatically identify similar regions throughout your current collection.

![01_overview_fig5](https://github.com/user-attachments/assets/b140b065-c266-4343-8ffd-09eab728303f)
**Figure 5.** Visual Search for Similar Pagoda Shapes in IMMARKUS 

* Read more about [Visual Search](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#visual-search)

## Copying Snippets to Your Clipboard

IMMARKUS features clipboard copying of annotation snippets for easy reuse, sharing, and collaboration. You can choose to copy either the bounding box or the exact shape of an annotation.

![01_overview_fig5](https://github.com/user-attachments/assets/3f6a266f-068d-4e9f-a1b5-f2d11d4322ca)
**Figure 6.** Copying Exact Shape Snippet Drawn in IMMARKUS to Local Application (Image: 清陳士倌聖帝明王善端錄（唐後周）　冊　唐太宗九。國立故宮博物院，台北，CC BY 4.0 @ www.npm.gov.tw)

* Read more about [Copying a Shape as an Image Snippet](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#copying-a-shape-as-an-image-snippet)


## Designing Your Own Data Model

IMMARKUS includes a form-based editor for creating and managing personal data models. The data model is designed around the concepts of **Entity Classes** and **Properties**.

- Use __Entity Classes__ to annotate classes of concepts or things (e.g., a city wall, a bridge, a human figure, an animal, a plant).
- Define __Properties__ for your Entity Classes, to record specific details about entity classes (e.g., name, dimensions, location, identifier). 
- Your data model can be __hierarchical__. Each entity class can have a parent class. Properties of the parent class are automatically inherited by its child classes. This allows you to define properties shared between parent and child entity classes, as well as properties that are particular to child classes.

<img width="958" alt="Screenshot 2024-03-04 at 13 11 01" src="https://github.com/rsimon/immarkus/assets/160752064/b8d54fa9-53dc-414e-b291-d62f46b76a9b">

**Figure 7.** Defining Entities in IMMARKUS


* Read more about [Designing a Data Model](https://github.com/rsimon/immarkus/wiki/04-Designing-a-Data-Model)

## Property Type Options

IMMARKUS offers a range of data types that you can use to capture properties of different entity classes. Think of it as a personal "database builder" for your data model. The following data types are currently available:

- Text 
- Number
- Options
- Number Range
- URI
- Geo-coordinates
- Measurement
- Color - Select color directly from the image via the built-in picker and record it as a HEX value.
- External Authority - Connect an entity class to external authority services (e.g., [TGAZ (Temporal Gazetteer)](https://maps.cga.harvard.edu/tgaz/), [CBDB (China Biographical Database)](https://projects.iq.harvard.edu/cbdb/home), and Wikipedia) by linking their URIs.

<img width="978" alt="Screenshot 2024-03-04 at 11 45 01" src="https://github.com/user-attachments/assets/1b5845c2-4221-438d-938e-b32c7ada79e0">

**Figure 8.** Defining Properties in IMMARKUS

* Read more about [Property Options](https://github.com/rsimon/immarkus/wiki/04-Designing-a-Data-Model#property-options)

## Relation Annotation 

With IMMARKUS you can add relationships between annotated entities. You have the option to create directed or undirected relations and set constraints on the source and target entities.

![01_overview_fig7](https://github.com/user-attachments/assets/23f543ec-f5ab-4a06-aace-78abfba620ec)  
**Figure 9.** Creating a Relation between Two Entities in IMMARKUS

* Read more about [Adding Relationships between Entities](05-Annotating-Images#adding-relationships-between-entities)

## Knowledge Graph Visualization

IMMARKUS features a **Knowledge Graph** Mode for visualizing and exploring relationships between image corpus folders, images, entities, and annotations.

![01_overview_fig8](https://github.com/user-attachments/assets/a64d87a5-0608-4d59-b22a-8af39e25074d)  
**Figure 10.** Navigating Annotations in Knowledge Graph Mode in IMMARKUS

* Read more about [Exploring Data in Knowledge Graph](https://github.com/rsimon/immarkus/wiki/07-Exploring-Data-in-Knowledge-Graph)

## Multilingual UI

IMMARKUS has a multilingual user interface. You can switch between languages (currently English and Japanese) from the home page or the settings menu. Get in touch if you'd like to collaborate on adding more languages.

![01_overview_fig11](https://github.com/user-attachments/assets/1e38f2ac-7c16-4692-8a90-487de05fbec0)  
**Figure 11.** Selecting Japanese as the Display Language in IMMARKUS

Japanese UI support was added with contribution from [@nakamura196](https://github.com/nakamura196).Get in touch if you'd like to collaborate on adding more languages.

## Other IMMARKUS resources
- [**Upcoming Events**](https://www.infrastructurelives.eu/events/) hosted by the [RegInfra](https://www.infrastructurelives.eu/) project
- [**Previous Workshop Recording**](https://www.infrastructurelives.eu/events/30-03-2026-video-iiif-friday-immarkus-workshop/) for [IIIF‑Friday 13: IMARKUS‑workshop](https://meemoo.be/nl/vormingen-en-events/iiif-friday-13-immarkus-workshop?ref=editor.infrastructurelives.eu), hosted by [meemoo](https://meemoo.be/en?ref=editor.infrastructurelives.eu)
- [**IIIF Training on Creating and downloading Annotations**](https://training.iiif.io/iiif-online-workshop/day-four/annotating-immarkus.html) by the [IIIF Community](https://iiif.io/community/)
