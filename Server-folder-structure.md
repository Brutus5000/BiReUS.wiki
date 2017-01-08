The server can handle many repositories at once.
Here is the basic server folder structure:

* \<Named Repository r>
  * info.json (contains url, latest_version)
  * latest.zip (content of the latest version in one zip)
  * \<Name Version v>
    * \<content> (files and folders)
    * .delta_to (folder)
      * \<version target>.zip (contains the delta from the version v to the target version)