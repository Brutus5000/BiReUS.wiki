The client manages only one repository at once.
Here is the basic folder structure:

* \<content> (any files and folders)
* .bireus
  * [[info.json|info.json-specification]]
  * versions.gml (a graph file that contains the patches between all versions)
  * \<version source>\_to\_\<version target>.tar.xz (many files that have been downloaded from server)