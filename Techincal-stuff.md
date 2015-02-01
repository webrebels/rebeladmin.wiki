# Archiving old sites

First off, create a _gh-pages_ branch.

Then save the website down by with _wget_:
* start the site
* then run this

   ```wget --recursive --no-clobber --page-requisites --html-extension --convert-links --restrict-file-names=windows --no-parent http://localhost:8000```
* Then you must edit out any script issues which might occur
* Push it up to GitHub