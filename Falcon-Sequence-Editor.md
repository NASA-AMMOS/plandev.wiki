# Falcon Sequence Editor

Falcon sequence editor is a web-based Visual Studio Code (VS Code) text editor that supports command code completion, error diagnostics, tooltips, syntax highlighting, snippets, and the rest of VS Code’s rich feature set. To use Falcon, click the editor button in the left navigation panel of the Aerie UI. This launches a standalone test instance of the editor in the browser. 
Falcon sequence editor can be integrated with SEQGEN adaptations of missions by simply adding the SMF file, which is input to SEQGEN, to the Falcon sequence editor workspace. The editor will parse this file and use it to validate sequences against. The editor also outputs sequences in both the SASF and SATF formats, which can be ingested by SEQGEN to create SSF file, which is then fed to SCMFGEN to generate SCMF files. In Figure 1 below, the SMF file can be seen in the workspace. As users start typing valid command stems, an autocomplete option appears,  filtering and listing all commands starting with that stem. Additionally, Figure 8 shows the support for real-time sequence validation as users type commands. Wrong command stems, missing parameters, or wrong parameter names, types and ranges will be highlighted and an error message will be displayed upon hover. 



![](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/UserGuideImages/fig%207.png)
Figure 1: Auto completion of commands based on smf file uploaded to the workspace. 

![](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/UserGuideImages/fig%208.png)
Figure 2: Hinting and linting of wrong parameter names for a command. Similar tooltip error messages will be shown for wrong parameter types and ranges. 

All the files created in this application live in users local machine at the moment. However, there is an inherent support for pointing the application to a GIT repo where sequence files may be shared and stored for the whole mission. GIT functionality will be readily available if workspace is pointed to a folder that contains a .git file. For more advanced integration on VS Code and GIT, please refer to the VS Code user guide. 

Users can easily create, delete, rename files and folders as shown below in Figure 3. 

![](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/UserGuideImages/fig%209.png)
![](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/UserGuideImages/fig%2010.png)
Figure 3: To create files and folders use the icons shown at the upper right corner of the first image. To rename any file or folder double click on the name, which will turn name field into an input box. 

To invoke Seqgen users need to click a button that shows up at the bottom of the Falcon editor window that says “run Seqgen”. Note that the button will only show up if Seqgen is installed on the machine that application is executing on. Users can SSH into a machine that runs SEQGEN from their local applications. Instructions on VS Code SSH extension can be found in VS Code user guide. The output SSF file will be returned to the user workspace. If the workspace is a GIT repo then the output files will be added to the repo as changed files but not as commits. To push them to the repo,  users need to do a commit and push. 
