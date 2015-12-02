# Commands

## Starting a new pasc image gallery
Create FIVE image enrollment files (you can set the enrollment directory to something different):
```sh
cd /mnt/nas/db/pasc/
mkdir /mnt/4TB/test/pasc
doFiveImageEnroll -bee still_gallery.265.BEE.xml -v -display -enrollDir /mnt/4TB/test/pasc -l /mnt/4TB/test/pasc/log.enroll.txt
doFiveImageGalleryFinalize -enrollDir /mnt/4TB/test/pasc -l /mnt/4TB/test/pasc/log.final.txt

cd /mnt/image-db/PoliceData/
mkdir /mnt/4TB/test/PoliceData
doFiveImageEnroll -bee still_gallery.20265.BEE.xml -v -display -enrollDir /mnt/4TB/test/PoliceData -l /mnt/4TB/test/PoliceData/log.enroll.txt
doFiveImageGalleryFinalize -enrollDir /mnt/4TB/test/PoliceData -l /mnt/4TB/test/PoliceData/log.final.txt
```
The two BEE files use absolute paths to the images starting from /mnt/nas for the pasc data and /mnt/image-db/ for the Police data.

```sh
cd /mnt/nas/db/pasc/
doFiveVideoToStillSearch -pasc -enrollDir /mnt/4TB/test/pasc -l /mnt/4TB/test/pasc/log.search.txt

cd /mnt/image-db/PoliceData/
doFiveVideoToStillSearch -pasc -enrollDir /mnt/4TB/test/PoliceData -l /mnt/4TB/test/PoliceData/log.search.txt
```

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