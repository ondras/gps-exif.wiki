General workflow for digital photo GPS/EXIF management

  1. Rotate (`jhead -autorot *`)
  1. Load all files into the webapp
  1. Manually correct and/or position key photos
      * Alternatively, use the [overview](https://github.com/ondras/gps-exif/blob/gh-pages/scripts/overview.sh) script to check status quo
  1. Use the [fillgpstime](https://github.com/ondras/gps-exif/blob/gh-pages/scripts/fillgpstime.sh) script to fill in missing GPS timestamps
      * This script needs a proper local time zone difference to be set
  1. Use the [img2gpx](https://github.com/ondras/gps-exif/blob/gh-pages/scripts/img2gpx.sh) script to generate a GPX log from correctly geotagged photos
  1. Use the [gpx2img](https://github.com/ondras/gps-exif/blob/gh-pages/scripts/img2gpx.sh) script to interpolate GPS data back from the log into remaining photos
  1. Re-load the webapp to check and fine tune final positions
  1. Erase bad shots, stitch panoramas, ...
