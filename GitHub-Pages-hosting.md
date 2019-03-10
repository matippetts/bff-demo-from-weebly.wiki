Pros:
* free for public repos
* included in price for private repos
* build-on-commit

Cons:
* only supports Jekyll site generator
  * somewhat elaborate setup for MacOS 
  * markdown features are somewhat restrictive
* only allows whitelisted Jekyll plugins (but see below)
  * excluding jekyll-admin CMS
* not sure about custom domain URL rewriting
* only publishes from one source (gh-pages branch or /docs in master branch)

Note: 3rd-party plugins are supported if the site is built locally (e.g. using [Kickster](http://kickster.nielsenramon.com/)) or from the cloud (e.g. using [static-publisher](https://github.com/static-publisher/static-publisher)) and the output uploaded to GitHub, rather than just uploading sources and letting GitHub Pages do the build itself.
