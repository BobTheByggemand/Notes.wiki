# Commands

## Starting a new pasc image gallery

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

Create FIVE image enrollment file:
```sh
cd /mnt/4TB/image-db/Home-Office-FALL/
doFiveImageEnroll -bee gallery-bee.xml -v -display -enrollDir .
doFiveImageGalleryFinalize -enrollDir .
```