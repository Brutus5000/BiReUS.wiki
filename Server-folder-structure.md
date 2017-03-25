The server can handle many repositories at once.
Here is the basic server folder structure:

* \<Named Repository r>
  * info.json (contains url, latest_version)
  * versions.gml (a graph file that contains the patches between all versions)
  * latest.tar.xz (content of the latest version in one compressed file)
  * \_\_patches__
    * \<version from>\_to\_\<version to>.tar.xz (contains the delta from the version v to the target version)
  * \<Named Version v>
    * \<content> (files and folders)