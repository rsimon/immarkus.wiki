When working with IMMARKUS, you may occasionally encounter performance issues or application errors. This page covers the most frequently reported problems and how to resolve them. 

*(Note: If you are experiencing issues specifically related to IIIF manifests, please refer to the dedicated [Troubleshooting IIIF Manifest Imports](https://github.com/rsimon/immarkus/wiki/Troubleshooting-IIIF-Manifest-Imports) section.)*

## Issues Related to Importing Images

### Images Loading Slowly or Failing to Load
If images in IMMARKUS load slowly or fail to appear, your browser cache is likely full. Clearing the cache often resolves this issue.

**To clear your browser cache:**
* **On Chrome:** Go to `⋮` > **Settings** > **Privacy and security** > **Delete browsing data** → Select **Cached images and files** > Click **Delete data**, then restart the browser.
* **On Edge:** Go to `···` > **Settings** > **Privacy, search, and services** > **Clear browsing data** → Select **Cached images and files** > Click **Clear now**, then restart the browser.


### Blank Screen When Opening Images
If IMMARKUS shows a blank screen when opening images or the window freezes, hardware acceleration is likely disabled in your browser.

**To enable hardware acceleration:**
* **On Chrome:** Go to `⋮` > **Settings** > **System** → Toggle on **Use hardware acceleration when available**, then click **Relaunch** to restart Chrome.
* **On Edge:** Go to `···` > **Settings** > **System and performance** → Click **System** → Toggle on **Use graphics acceleration when available**, then restart the browser.


### IIIF Images Not Rendering (Grey Boxes)
If a IIIF manifest imports successfully, but the images render as solid grey boxes in the Image Gallery and fail to load in Annotation Mode, please refer to the dedicated [Manifest Imports Correctly But Images Are Not Loading](https://github.com/rsimon/immarkus/wiki/Troubleshooting-IIIF-Manifest-Imports#3-manifest-imports-correctly-but-images-are-not-loading) section. This guide provides detailed steps for diagnosing slow server responses, network or firewall restrictions, and CORS issues.

## Issues Related to Annotating Images with Smart Tools

### Getting Stuck in [Auto Select](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#auto-select)
If the interface hangs or becomes unresponsive while trying to automatically select or bound an area, try the following steps:
* **Refresh the interface:** Reload the page to reset the selection.
* **Adjust the detection area:** Extremely high-resolution images or IIIF manifests can slow down the autoselect algorithm. Try zooming in closer to your target; this narrows the detection area, reduces visual clutter, and allows the algorithm to focus on and detect the object faster.


### Getting Stuck When Indexing Images for [Visual Search](https://github.com/rsimon/immarkus/wiki/05-Annotating-Images#visual-search)
If the progress bar for indexing images halts and fails to complete, consider these potential fixes:
* **Check connection:** Verify that your internet connection to the server remains stable.
* **Reload and try again:** If it remains stuck, reload and try again. Ensure your computer does not go to sleep during indexing.
* **IIIF manifest issues:** IMMARKUS will try to skip manifests that cannot be accessed and produce an error list after the indexing process is completed. Check the [Troubleshooting IIIF Manifest Imports](https://github.com/rsimon/immarkus/wiki/Troubleshooting-IIIF-Manifest-Imports) section for help with common IIIF access issues.