# Upload Page
The upload page is the main page for creating new restaurants, items, and adding new images, rating, and comments. 


Requirement 1
Navigation
When on the item page and a user chooses to add a new image the user is redirected to the upload page to complete the upload process. Only the image, rating, tags, and comments should show on this page. The selected image(s) should be shown and begin ready for upload. In the url, the restaurant and item id will be listed. 

Event
If the user navigates to the upload page by the + button, then the restaurant and item id will be cleared. Any previously selected images from another item shall be cleared and require repeated upload. 

Reasoning
This helps prevent any accidental image upload to new items. In the process the image cache is cleared.