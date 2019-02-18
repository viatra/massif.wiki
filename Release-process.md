* [Run Jenkins build](https://build.incquerylabs.com/jenkins/job/Massif/job/master/build?delay=0sec) with parameter BUILD_TYPE = release
* Move artifacts to appropriate location on static.incquerylabs.com
* Add release update site to composite release update site
* Update links in [install guide](https://github.com/viatra/massif/blob/master/docs/hu.bme.mit.massif.doc/src/main/asciidoc/user/install_guide.asciidoc)
* Publish documentation with `releng/publish-doc`
* Add tag
* [Add GitHub release](https://github.com/viatra/massif/releases/new)
* Bump version:
```
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=[new version]
```