### Get code source from GitHub
To run Gen* from source code, first of all, we need to [install the GIT version of GAMA](https://github.com/gama-platform/gama/wiki/G__InstallingGitVersion). After installing the source of GAMA, you can proceed with importing the source code of Gen*.

The Gen* source code should now be downloaded from the GIT repository (hosted by GitHub). A local clone of the remote repository will be created ; then the projects will be (logically) imported into the Eclipse workspace.

1. Open the Git perspective:
  * Windows > Open Perspective > Other...
  * Choose Git.
  ![GIT perspective](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Git_perspective.png)
2. Click on "Clone a Git repository" 
![Clone repository](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Clone_repository.png)
  * In Source Git repository window:
    * Fill in the URI label with: https://github.com/anvd/genstar.git
    * Other fields will be automatically filled in. 
![Source GIT repository](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Source_Git_repository.png)

  * In Branch Selection windows,
    * check the master branch
    * Next
![Master branch](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Master_branch.png)

  * In Local Destination windows,
    * Choose a Directory (where the source files will be downloaded).
    * Everything else should be unchecked
    * Finish
![Local destination](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Local_destination.png)

### Import projects into workspace
You have now to import projects into the workspace (notice that the folders downloaded during the clone will neither be copied nor moved).

1. In the Git perspective and the Git Repositories view, Right-Click on "Working Directory" inside the gama repository, and choose "Import projects" 
![Import projects](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Import_projects.png)
  * In the Select a wizard to use for importing projects window:
    * "Import existing projects" should be checked
    * "Working Directory" should be selected
  ![Import existing projects](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Import_existing_projects.png)
  * In Import Projects window:
    * Uncheck « Search for nested project »
    * Check the projects you want to import
    * Finish
  ![Import projects detail](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Import_projects_detail.png)
2. Go back to the Java perspective
3. Clean project (Project menu > Clean ...)

### Declaring GAMA & Gen* dependency
To make GAMA recognise Gen*, open gama.1.7.Eclispe_3_8_2.product then add "ummisco.genstar.feature" feature to the list of dependencies.
![Genstar feature](https://github.com/anvd/genstar/blob/wiki/Wiki_Genstar/images/Genstar_feature.png)

### Run GAMA
1. In the `msi.gama.application` plugin, open the `gama1.7.Eclipse3_8_2.product` file
2. Go to "Dependencies" tab and click on "Add required"
3. Click on Synchronize
4. Click on Launch an Eclipse Application

Gen* should now have been integrated into GAMA. Some sample demonstration models are available in the "ummisco.genstar.gama.models". We can use them in GAMA by importing existing projects into GAMA workspace.