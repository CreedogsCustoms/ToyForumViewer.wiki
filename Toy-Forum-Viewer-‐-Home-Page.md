# Welcome to the Unofficial TFW2005 Thread Images Viewer! 

This browser extension streamlines your forum browsing experience by automatically scanning threads to locate images and videos, then presenting them in an intuitive interface designed for effortless filtering, sorting, and viewing.

![](https://raw.githubusercontent.com/CreedogsCustoms/ToyForumViewer/refs/heads/main/big%20thread.png)

## How to Use the TFW2005 Image and Video Extension
First, install the extension into Chrome (Windows, Mac OS, Chrome OS), Edge (Windows), or Orion (iOS, Mac OS Android; *Chrome version of the extension):

* [TFW2005 Image Viewer - 2.0 - Chrome Store](https://chromewebstore.google.com/detail/tfw2005-image-viewer-20/aifhcfeaelbjjanfnigagipgkpccaphl?authuser=0&hl=en)
* [TFW2005 Image Viewer - 2.0 - Edge Store - Coming soon]

## Searching and Viewing
Once installed, visit any TFW2005.com forum thread and activate the extension. A new browser tab will open and begin searching the thread for images and videos. You can start viewing results immediately while the search is in progress. For large threads, you can leave the tab open and return to the original browser to view other posts; the search will run in the background until complete.  

I highly recommend searching one large thread at a time, to save tfw2005.com server resources, reduce the chance of being blocked by Cloudflare, and minimize corrupting the browser’s local storage.

![](https://raw.githubusercontent.com/CreedogsCustoms/ToyForumViewer/refs/heads/main/Indexing.png)

When viewing images, the application only loads 150 images at a time, so that your browser doesn't overload attempting to display every image it found on one page. As you scroll to the bottom of the page, it will automatically load in the next 150 images.

![](https://raw.githubusercontent.com/CreedogsCustoms/ToyForumViewer/refs/heads/main/autoloadmore.png)

## Controlling the Search
You can pause the search at any time and resume it by clicking the resume button. If you close the browser tab, the search will automatically continue the next time you activate the extension for that specific thread.

![](https://raw.githubusercontent.com/CreedogsCustoms/ToyForumViewer/refs/heads/main/PauseResume.png)

## Local Storage and Re-indexing
The indexer now saves all results locally. This means you only need to run a large search (e.g., 500+ pages) once. You can then filter and search the results as often as you want without re-indexing. When you revisit a thread's images later, the background indexer will automatically scan for any new pages and also re-scan the first and last pages for updates or new images.

## Filtering Options
You have several ways to filter your results:

* **By User**: Use a convenient dropdown list of all users who posted images. The number of images and videos they've posted is shown next to their name.

![](https://raw.githubusercontent.com/CreedogsCustoms/ToyForumViewer/refs/heads/main/Userfilter.png)

* **By Page Range**: Filter by the first 5 pages, last 5 pages.

* **By Post Date**: Filter by specific post date ranges.

![](https://raw.githubusercontent.com/CreedogsCustoms/ToyForumViewer/refs/heads/main/date%20filter.png)

* **By Media Type**: Choose to display only images, only videos, or both. The extension displays all images within posts, including uploaded images, thumbnails, attachments, and external images. User avatars and signature images are ignored.

![](https://raw.githubusercontent.com/CreedogsCustoms/ToyForumViewer/refs/heads/main/videofilter.png)

## Sorting and Saved Criteria
The results can be sorted by **newest first** or **oldest first**. The application saves your last-used search criteria for each individual thread. When you load a thread, your previous filters and sorting preferences will be automatically applied. You can always revert to default settings by clicking the **clear button**.  By default, the system sorts results by oldest first. This prevents the screen from continuously loading new images while you're initially searching a thread. Once the indexing is complete, you can switch to newest first, and this setting will remain until you clear the search criteria.

## Managing Threads
The application allows you to conveniently switch between threads you've previously indexed without needing to reload the TFW2005.com website or navigate to specific threads. This allows for quick access to your favorite image threads. If you no longer need a thread in your list, you can delete it and its content. If you encounter issues with a particularly large thread, you can easily reindex it from scratch.

![](https://raw.githubusercontent.com/CreedogsCustoms/ToyForumViewer/refs/heads/main/switchthread.png)

## Linking Back to TFW2005.com
The application provides direct links back to TFW2005.com for every item, including the forum, thread, post, image, and member profile.

## Version 2.0 Compatibility:

**Personal Computers**
* Chrome on Windows, Mac OS, and Chrome OS
* Edge on Windows
* Orion on Mac OS (*Chrome version of the extension)

**Mobile Devices**
* Orion on iOS and Android (*Chrome version of the extension)

## Deprecated Versions:

**Firefox - Toy Forums Image Viewer Extension:**

[Toy Forums Image Viewer – Get this Extension for Firefox](https://addons.mozilla.org/en-US/firefox/addon/toy-forums-image-viewer/)

**Safari iOS - Toy Forums Image Viewer Extension:**

[‎Toy Forums Image Viewer](https://apps.apple.com/us/app/toy-forums-image-viewer/id1609012715)
_Not available at this time_

**Safari MacOS - Toy Forums Image Viewer Extension:**

[‎Toy Forums Image Viewer](https://apps.apple.com/us/app/toy-forums-image-viewer/id1609012715)
_Not available at this time_

## TODO List:
* Format image count number (needs comma)
* Allow User to collapse search criteria