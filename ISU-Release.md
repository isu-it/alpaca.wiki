User the following step to create a patched release.  Make sure to follow the version numbering schema, specifically that the version starts with "isu-".

* `git clone https://github.com/isu-it/alpaca.git alpaca-isu`

* `cd alpaca-isu`

* `npm install gulp -g`

* `npm install bower -g`

* `npm install`  //ignore errors

* `bower cache clean` // may not be needed

* `npm start`

* Create a directory "dist" in the root of the project.

* Copy the "lib" and "build/alpaca" directories to it.

* `git add dist -f`

* `git commit -m "alpaca release build isu-<alpaca-version>.<isu-version>"`  eg: isu-1.5.14.1

* `git tag isu-<alpaca-version>.<isu-version>`

* `git push origin isu-<alpaca-version>.<isu-version>`