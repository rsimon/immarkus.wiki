This guide covers common issues you may encounter when importing IIIF manifests into IMMARKUS. If you see one of the following errors, these steps may help you resolve or diagnose the problem.

### 1. Error: "Failed to fetch. Server may restrict access."

This error indicates that the collection that hosts the manifest may possibly block external access. You can view the IIIF images in the collection's own website, but importing the manifest into external tools like IMMARKUS is restricted.

__What you can do:__

- __Verify the manifest link:__ Ensure you are using the correct manifest URL. A common mistake is pasting the URL of a page displaying the zoomable image rather than the manifest, which may also lead to this error. Note that in some collections, the manifest URL can be a bit hard to find. You may have to scroll down or open an additional dropdown to get to it. We have collected some examples below.

- __Test in other viewers:__ Try opening the manifest in alternative viewers like [Universal Viewer](https://universalviewer.io/) or [Theseus Viewer](https://theseusviewer.org/). If the manifest doesn’t load there either, the issue is with the source server, not IMMARKUS.

- __Contact the collection administrators:__ The collection may have inadvertently blocked external access. Some collection maintainers may not be aware that they need to explicitly enable a server setting called CORS (Cross-Origin Resource Sharing) to allow access. When contacting them, reference [this IIIF implementation guide](https://iiif.io/guides/guide_for_implementers/#other-considerations) for technical details.

__Examples:__ Make sure you import the IIIF manifest URL (green), not the web page URL (red).

![example-yale](https://github.com/user-attachments/assets/8ec48019-b42e-49c7-a0f1-dce45d374646)

![example-oxford](https://github.com/user-attachments/assets/c8b3d359-cf41-4be2-ac45-ffd97999a23c)

![example-loc](https://github.com/user-attachments/assets/5ff2a429-585b-4947-bbf8-07c7d37af3ed)

**Tip:** The IIIF manifest URL may not always be immediately visible in the digital collection viewer. Try checking the *Download* or *Share* section—look for the IIIF icon, click it, and copy the URL from the pop-up page.

> If the copied URL fails to import, try removing the query string (everything from the `?` onward).  
> For example, change:    
> `https://lib.is/IE16730632/manifest?manifest=https://lib.is/IE16730632/manifest`   
> to   
> `https://lib.is/IE16730632/manifest`  

![troubleshoot_tip1](https://github.com/user-attachments/assets/54e57ab7-e71f-465b-9267-fb7c0aa30dbb)  

<br><br>

![troubleshoot_tip2](https://github.com/user-attachments/assets/1d3d9147-da44-4fdf-b701-763e4d58c685)  

### 2. Error: "The provided input is not a valid URL"

This error appears when the URL is incorrectly formatted. Note that IMMARKUS requires secure HTTPS URLs–standard browser security will otherwise prevent importing content from non-secure HTTP sites.

__What you can do:__

- __Check URL format:__ Ensure the URL starts with `https://`. For example:
  - Correct: `https://example.com/manifest.json`
  - Incorrect: `example.com/manifest.json` or `http://example.com/manifest.json`
- __Try opening the URL in browser:__ Paste the URL into your browser address bar. If it doesn’t load correctly, the link itself might be broken.

### 3. Error "Collection manifests are currently unsupported"

This error occurs when the URL you've entered points to a __IIIF Collection__ rather than an individual manifest. Collections are containers that group multiple IIIF Presentation manifests together. Currently, IMMARKUS only supports importing individual presentation manifests.

__What you can do:__

- __Examine the collection in your browser:__ Open the collection manifest URL in your browser. It will typically display as a JSON file containing a list of manifests.
- __Copy individual manifest URLs:__ Locate the items or manifests section within the JSON, where you'll find URLs for individual presentation manifests.
- __Import manifests one by one:__ Copy the URL for each specific presentation manifest you wish to work with and import them individually into IMMARKUS.

### 4. Manifest Imports Correctly But Images Are Not Loading

Sometimes IMMARKUS imports the manifest successfully, but images appear broken in the overview, and the annotation view fails to load. (Note that some image servers respond slowly, and images from certain collections may take longer to display!)

__What you can do:__

- __Test in other viewers:__ Open the manifest in [Universal Viewer](https://universalviewer.io/) or [Theseus](https://theseusviewer.org/) and check if the images load there.

- __Try a different network:__ Missing images may indicate firewall restrictions. If possible, connect through a different network (like your mobile data) to determine if your current network is blocked by the collection server's security measures. 

- __Contact the collection:__ If you appear to be blocked, reach out to the collection administrators with the exact URL you're trying to access.  To facilitate unblocking, provide your IP address (which you can find out with services like [whatismyipaddress.com](https://whatismyipaddress.com/)).

### 5. Error: "Invalid URL: web page"

This error appears when you've entered a URL that points to a regular web page rather than a IIIF manifest. (This often happens when you accidentally paste the URL of the page displaying the zoomable image rather than the manifest itself.)

__What you can do:__

- __Make sure to paste a link to a valid IIIF manifest.__ On the web page displaying the digital object, look for a IIIF icon or links labeled "IIIF manifest". (See [section 1](https://github.com/rsimon/immarkus/wiki/Troubleshooting-IIIF-Manifest-Imports#1-error-failed-to-fetch-server-may-restrict-access) for examples.)

### 6. Error: "Invalid URL: image file"

This error occurs when you've entered a URL that points directly to an image file (.jpg or .png). IMMARKUS does not support importing image files from URLs directly. 

__What you can do:__

- __To import an image file to IMMARKUS:__ download the image to your computer and copy it into your work folder. IMMARKUS will then pick it up as a standard (non-IIIF) image next time you open the folder.

### 7. Error: "Server responded: HTTP XXX"

This error means the collection server couldn't successfully deliver the manifest. The error code provides specific information about the problem:

- `404 Not Found`: The manifest URL doesn't exist on the server.
- `403 Forbidden`: The manifest requires authentication or access is restricted.
- `500 Internal Server Error`: The server encountered an interal problem processing the request.

__What you can do:__

- __Verify the URL:__ Ensure you are using the correct and complete manifest URL.
- __For 500 errors, retry later:__ Server issues are often temporary. Try again after some time.
- __For persistent 403 or 404 errors:__ Contact the collection administrators to verify the manifest's availability and access permissions.

## Need Further Assistance?

If these solutions don't resolve your issue or you encounter an error not listed above, please contact us at [infrastructurelives@kuleuven.be](mailto:infrastructurelives@kuleuven.be). To help us diagnose your problem, please include:

- The exact URL you are trying to import
- The complete error message
- Screenshots illustrating the issue
- A summary of troubleshooting steps you've already attempted
