# Using the interface
Once you have logged in to the system, you will land on a page which is split into three parts.
The overview map, the panoramic image viewer and the form panel.

## Form panel
This is shown in the lower part of the application. It is the interface over which the user provides
all information about the screened building. On the left is a table with all buildings which are part of
the task the user logged on to. Clicking on a row in the table will select the get all information
stored about the building in the database and populate the forms in the right part of the form panels.
The right part of the form panel has several tabs relating to different attribute classes of a building,
for example the material, the age, height or occupancy information. In each of the tabs a series of drop down
menus for each of the buildings attribute are available. The user can change the selected attribute value
by choosing another value from the drop down menu. Some fields allow the user to enter custom values as
for example building height or building age. On the last page is a comment field where a user can leave a 
free text note in case he wants to make a comment for example if a building was not visible or anything else
special was encountered while screening the building. Once a user has provided all attribute values he could assess.
He can tick the small box close to the completed label on the bottom left and click on "Update Building" beneath to
store the provided information in the database. The status of the building in the table will be shown
as COMPLETED instead of UNMODIFIED. In case the user is not finished but intends to come back to the buidling at a
later stage he can only click on "Update Building" without ticking the "Completed box" and the buildings attributes
will be stored in the database but the buildings status will be set to MODIFIED instead of COMPLETED. In any case
a building can always be selected again and the data stored will be shown in the attribute fields of the form.
If a user selects  a building from the table the corresponding building will be highlighted and zoomed to in the map
(top right) and the closest image will be shown in the panoramic viewer (top left).

## Map
On the top right is a map which shows a satellite view of the region where the buildings that should be screened
are located. Furthermore, the footprints of the buildings are shown as polygons and the location of images available
near the buildings are shown as circles. The map is interactive, which means, the user can pan, zoom and click on
the displayed buildings and image locations. If clicking on a building footprint, the available information for the building are loaded in the form panel at the bottom of the interface and the image closest to the image is selected and shown in the panoramic image viewer in the top left. In case the user wants to select a different image he can
click on one of the circles in the map, which will cause the panoramic viewer to load the image at this location.

## Panoramic image viewer
On the top left is the panoramic image viewer. When the user logs in no image is shown. As soon as the user selects an image (represented as circles) on the map the image is loaded in the panoramic viewer. If the user selects a building on the map or in the table of the form panel, the closest available image to the buildings location is loaded and an attempt to orient the image in direction of the building is made. The approximate location of the building is indicated by a marker with the letter "i". This indicator is calculated from the available location
information of the images and the buildings, due to several reasons this may lay not on the building so
the user has to make sure by comparing what is shown in the image with what he can identify from the satellite map
that he is screening to correct building, i.e., the one shown on the map. Since the footprints usually stem form external sources and are often digitized from satellite images they might be wrong, i.e., too small or covering more
than one building and so on.

# Example and Training Data Set
Due to security concerns and privacy reasons there is no example data set disseminated with this application. Any user who is interested in testing the application is requested to send an e-mail request to the developers and will be
provided with credentials to access a training data set on one of our servers.

# Generating surveys and tasks
In the scripts directory is a small R script which can help in creating tasks from a conducted survey.
