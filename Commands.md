# Commands

## Starting a new pasc image gallery
Create FIVE image enrollment files (you can set the enrollment directory to something different):
```sh
cd /mnt/nas/db/pasc/
doFiveImageEnroll -bee still_gallery.265.BEE.xml -v -display -enrollDir .
doFiveImageGalleryFinalize -enrollDir .

cd /mnt/image-db/PoliceData/
doFiveImageEnroll -bee still_gallery.20265.BEE.xml -v -display -enrollDir .
doFiveImageGalleryFinalize -enrollDir .
```
The two BEE files use absolute paths to the images starting from /mnt/nas for the pasc data and /mnt/image-db/ for the Police data.

## Starting a new FALL image gallery
Create a BEE gallery from a directory of images:
```sh
cd /mnt/4TB/image-db/Home-Office-FALL/
createBEEStillFaceGallery -bee gallery-bee.xml -imageDir Images/Gallery -dataSet fall
```

Display images in gallery (sanity check):
```sh
cd /mnt/4TB/image-db/Home-Office-FALL/
doBEE -bee gallery-bee.xml -viewAll
```

Create FIVE image enrollment files:
```sh
cd /mnt/4TB/image-db/Home-Office-FALL/
doFiveImageEnroll -bee gallery-bee.xml -v -display -enrollDir .
doFiveImageGalleryFinalize -enrollDir .
```