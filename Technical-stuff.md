# Thrid party services

* Hosting: [Modulus](https://modulus.io/)
* DNS: [NameCheap](https://www.namecheap.com/) and [Domeneshop](https://www.domeneshop.no/),
* Video hosting: [YouTube](https://www.youtube.com/channel/UCM9cTs_C0PmTlHXTNrqTpnw) - kontor@webrebels.org
* Billing: [Sendregning.no](https://www.sendregning.no/)
* Tickets: [Tito.io](https://ti.to/) and [Stripe](https://stripe.com/no)
* Source code: [GitHub](https://github.com/webrebels)
* Email: [MailChimp](http://mailchimp.com/) & Mandrill and Google Groups Shared Inbox

# Configruing Google Groups Shared inbox with Domain registrar email forwarding

To prevent emails dying in personal inboxes, it is a great option to setup a Google Group as a _shared inbox_. This means that everyone sees all emails coming to an address. It provides transparency and it enables more than just one individual to answer emails in case or someone not being able to answer right away.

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