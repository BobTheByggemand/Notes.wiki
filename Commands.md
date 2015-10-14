# Commands

## Starting a new image gallery
Create a BEE gallery from a directory of images:
```sh
createBEEStillFaceGallery --beeFilePath GalleryBEE.xml --rootDir Images/Gallery --imageDir Images/Gallery --parseFilenameForActualId --v
```
Display images in gallery (sanity check):
```sh
doBEE --bee GalleryBEE.xml --rootDir . --v
```
Create FIVE image enrollment file:
```sh
doFiveImageEnroll --bee GalleryBEE.xml --rootDir . --v --display
doFiveImageGalleryFinalize
```