* Hosting: Nodejitsu
* DNS: Name Cheap
* Video hosting: Vimeo
* Billing: Sendregning.no
* Tickets: EventBrite and PayPal
* Source code: GitHub

# Archiving old sites

First off, create a _gh-pages_ branch in the conference year repo.

Then save the website down by with _wget_:
* start the site
* then run this

   ```wget --recursive --no-clobber --page-requisites --html-extension --convert-links --restrict-file-names=windows --no-parent http://localhost:8000```
* You should test the site using something lik [simple-server](https://www.npmjs.com/package/simple-server) to check that all CSS and scripts work as intended
* Then you must edit out any script issues which might occur
* Add the file CNAME with the following contents: ```<year>.webrebels.org```
* Push the gh-pages branch to github
* Update CNAME records on NameCheap. Subdomain is the year and URL is _webrebels.github.io._