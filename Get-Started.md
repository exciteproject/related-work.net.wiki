This is a quick and dirty Tutorial to get going. 

## Software to install / download
Download Eclipse 3.7 http://www.eclipse.org/downloads/packages/release/indigo/sr2

install maven http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html or just use
`sudo apt-get install maven2`

install git (We really hope there is nothing to add here)

several plugins for eclipse
* eclipse gwt plugin https://developers.google.com/eclipse/docs/getting_started
* eclipse maven plugin m2e  http://eclipse.org/m2e/
* eclipse gwtp plugin http://code.google.com/p/gwt-platform/wiki/EclipsePlugin

## get the data base
* from [data.related-work.net](http://data.related-work.net)
* you might wanna have the precompiled file to create an autocompletion http://blog.related-work.net/raw-data/small_auto_complete_index.txt.tar.gz or the full indexable file at: http://blog.related-work.net/raw-data/auto_complete_store.txt.tar.gz

## Checkout the project
* look into Config.java to find instructions on where to put your config file and what kind of fields should be set in the config file (this is probably the most crucial part. Anyone has a good solution to that?)
* Tell eclipse to have it going as maven 
* and as egit. 

maven should now download all the dependencies. 

Your fine lets go.
## deployment
soon to come. 