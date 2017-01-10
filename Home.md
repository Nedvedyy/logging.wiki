http://microapps.com/blog/auto-publishing-to-npm-by-travis-ci/

If you have an npm module hosted on Github and being built by Travis CI, you might find it convenient having Travis CI automatically publish successful builds to npm.The main idea is to get and paste a token to .travis.yml that would automate the npm publishing process. Let’s go through configuration together.

## Open Terminal and execute following commands:

sudo gem install json

gem install travis

Explanation: these gems are needed for token generation.

## setup .travis.yml file located in the module root directory and paste
For npm version 2+ your api_key can be found in your ~/.npmrc file
<br>$ travis setup npm --force
 
## All is left now is to commit and push changes to GitHub.

git add .travis.yml && git commit -m "Travis auto publish config" && git push


## Push based on the tag.

* git tag prod
* git push origin prod
