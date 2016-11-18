 - [ ] Checkout the tags in the dist, SDK, formatter, converter, ceylon-ide-common
 - [ ] Bump the versions in:
  * `plugin-ceylon-code/build.properties`
  * `CeylonIDEA.iml`
  * `plugin-ceylon-code/plugin-ceylon-code.iml`
  * `plugin-ceylon-code/source/org/intellij/plugins/ceylon/ide/ceylonCode/module.ceylon`
  * `.idea/libraries/Ceylon_IDE.xml`
  * `.idea/libraries/Ceylon_Runtime.xml`
 - [ ] Update the changelog in `META-INF/plugin.xml`
 - [ ] Run `ANT_OPTS="-Didea.is.internal=true" ant clean-all dist sdk intellij` from the dist
 - [ ] Commit the changes and create a tag
 - [ ] Create a GitHub release at `https://github.com/ceylon/ceylon-ide-intellij/releases`
 - [ ] Move the remaining open issues to the next milestone, and close the milestone
 - [ ] Upload the artifact to https://plugins.jetbrains.com/plugin/8625
 - [ ] Bump the versions again to the next SNAPSHOT version