These files are located in the `scripts/` subdirectory. They require the `exiftool` external program. You will need to pass a proper pathspec (i.e. `.` or `*.jpg`) as an argument.

  * [overview.sh](https://github.com/ondras/gps-exif/blob/gh-pages/scripts/overview.sh) prints an overview table showing all relevant geodata.
  * [fillgpstime.sh](https://github.com/ondras/gps-exif/blob/gh-pages/scripts/fillgpstime.sh) inserts a GPS time stamp into all files that have position data **but** are missing a GPS timestamp. This is necessary for a proper GPX log file.
  * [img2gpx.sh](https://github.com/ondras/gps-exif/blob/gh-pages/scripts/img2gpx.sh) creates a *fake* GPX log file, using already geotagged photo files as individual track points.
  * [gpx2img.sh](https://github.com/ondras/gps-exif/blob/gh-pages/scripts/gpx2img.sh) geotags all photos that do not already contain geoinformation. A GPX log file is necessary for this.

The `gpx.fmt` file is just a dummy GPX template for exiftool.