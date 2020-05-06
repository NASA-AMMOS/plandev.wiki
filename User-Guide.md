# Aerie 0.3 Users Guide 


# Overview

This document is a guide to how to make use of current Aerie capabilities as of Aerie 0.3 delivery. Aerie is a new software system to support activity planning, sequencing and spacecraft analysis needs of missions. Aerie is being developed by the MPSA element of Multi-mission Ground System and Services (MGSS), a subsystem of AMMOS (Advanced Multi -mission Operations System). This guide will be updated as new features are added. 

Aerie is a collection of loosely coupled services that support activity planning and sequencing needs of missions with modelling, simulation, scheduling and rule validation capabilities. Aerie will replace legacy MGSS tools including but not limited to APGEN, SEQGEN, MPS Editor, MPS Server, Slinc II / CTS and  ULSGEN. Aerie 0.3 provides mainly the following:

1. Merlin adaptation framework offering a subset of APGEN capabilities,
1. Merlin web GUI for activity planning,  
1. Merlin command line interface for activity planning, and
1. Falcon smart sequence editor GUI. 

# Prerequisites 
An adaptation is simply a software that models spacecraft behavior while performing a set of activities over a plan duration. Merlin adaptations can simulate a variety of states that are perturbed by executed activities, and governed by system models. Merlin plans describe a scheduled collection of activity instances with specified parameters. Documentation below guides users on how to upload an existing adaptation jar file, how to create plans with that adaptation, and how to edit and simulate those plans. For users to complete these steps, they should be able to build adaptations and have access to an Aerie installation. For details of how to create adaptations with Aerie refer to the [Mission Modeler Guide](https://github.jpl.nasa.gov/MPS/aerie/wiki/Mission-Modeler-Guide). For information on how to install Aerie services refer to the [Product Guide](https://github.jpl.nasa.gov/MPS/aerie/wiki/Product-Guide).  





# Merlin Planning Web GUI
Once Aerie services are installed on a mission server, Merlin planning web application will be available to the users, which provides a graphical user interface to create, view, update and delete adaptations and plans. This section will refer to the demo instance of Merlin planning web application available at: https://aerie-develop.jpl.nasa.gov/#/plans
 

Figure 1: GUI for creating new adaptations, and viewing a list of existing adaptations available in the adaptations service. 

## Upload Adaptations
Adaptations can be uploaded to the adaptation service through the web UI.  To navigate to the adaptation section, click on the middle icon on the navigation bar on the left. Once an adaptation jar is prepared following the steps in Section Creating Adaptations with Merlin Framework, it can be uploaded to the adaptation service with a name, version, mission and owner. The name and version must match the name and version specified in the adaptation.
Once the adaptation is uploaded it will be listed on the right handside table view shown in Figure 2. Adaptations can be deleted from this list using the context menu by right clicking on the adaptation. 

## Create Plans 
To navigate to the planning section, click on the top icon on the left navigation bar. Users can use the left panel to create new plans associated with any adaptation in the adaptation service. A start and end date has to be specified to create a plan.
Existing plans are listed on the plan list view. In the future there will be search and filter capabilities to facilitate finding plans. Use right click to reveal a drop down menu to delete and view plans. 



Figure 2 - Create plans and view existing plans. 

## View and Edit Plans

Once a user clicks on an existing plan, they can view contents, add remove activity instances, edit activity instance parameters in the plan. Plan view is split into the following four panels:
* Plan schedule visualization
* Plan Simulation visualization
* Activity Instances list 
* Side menu containing
* Activity Dictionary
* Activity instance details 

In the side menu panel, the activity dictionary is displayed. Once a type or instance is selected, users can view details such as metadata and parameters by turning the arrow keys down. Activities can be dragged into the timeline from the activity dictionary. Once instances are added they will appear in the Activity Instances list panel. 


Figure 3: Default panels in Merlin Planning UI. 

When a user clicks on an activity instance in the plan, the form to update activity parameters and start time will appear on the rightmost panel as shown in figure 5. Users can use this form view to remove instances from the plan. 


Figure 4: When an activity instance in plan is selected, it’s details will appear in the right most panel. 


Aerie UI provides a flexible arrangement where users can hide any of these panels by simply dragging dividers vertically. In Figure 6 this feature of the UI is illustrated. 



Figure 5: The bottom panels are dragged to the top edge completely leaving only one panels in view. 
	
Note that the existing planning UI is missing key information including but not limited to activity decomposition, activity constraints, global plan constraints, and scheduling rules. Once the Aerie backend provides mature simulation and scheduling capabilities, these UI elements will be revisited. 


# Falcon Sequence Editor

Falcon sequence editor is a web-based Visual Studio Code (VS Code) text editor that supports command code completion, error diagnostics, tooltips, syntax highlighting, snippets, and the rest of VS Code’s rich feature set. To use Falcon, click the editor button in the left navigation panel of the Aerie UI. This launches a standalone test instance of the editor in the browser. 
Falcon sequence editor can be integrated with SEQGEN adaptations of missions by simply adding the SMF file, which is input to SEQGEN, to the Falcon sequence editor workspace. The editor will parse this file and use it to validate sequences against. The editor also outputs sequences in both the SASF and SATF formats, which can be ingested by SEQGEN to create SSF file, which is then fed to SCMFGEN to generate SCMF files. In Figure 7 below, the SMF file can be seen in the workspace. As users start typing valid command stems, an autocomplete option appears,  filtering and listing all commands starting with that stem. Additionally, Figure 8 shows the support for real-time sequence validation as users type commands. Wrong command stems, missing parameters, or wrong parameter names, types and ranges will be highlighted and an error message will be displayed upon hover. 





Figure 6: Auto completion of commands based on smf file uploaded to the workspace. 


Figure 7: Hinting and linting of wrong parameter names for a command. Similar tooltip error messages will be shown for wrong parameter types and ranges. 
All the files created in this application live in users local machine at the moment. However, there is an inherent support for pointing the application to a GIT repo where sequence files may be shared and stored for the whole mission. GIT functionality will be readily available if workspace is pointed to a folder that contains a .git file. For more advanced integration on VS Code and GIT, please refer to the VS Code user guide. 

Users can easily create, delete, rename files and folders as shown below in Figure 10. 

Figure 10: To create files and folders use the icons shown at the upper right corner of the first image. To rename any file or folder double click on the name, which will turn name field into an input box. 

To invoke Seqgen users need to click a button that shows up at the bottom of the Falcon editor window that says “run Seqgen”. Note that the button will only show up if Seqgen is installed on the machine that application is executing on. Users can SSH into a machine that runs SEQGEN from their local applications. Instructions on VS Code SSH extension can be found in VS Code user guide. The output SSF file will be returned to the user workspace. If the workspace is a GIT repo then the output files will be added to the repo as changed files but not as commits. To push them to the repo,  users need to do a commit and push. 











## Appendix

CLI JSON DOWNLOAD PLAN FORMAT SAMPLE FILE:  

{
    "name": "example_plan",
    "adaptationId": "5df16e65a920f467637bac3a",
    "startTimestamp": "2018-331T00:00:00",
    "endTimestamp": "2018-332T00:00:00",
    "activityInstances": {
        "5e1caea5176cfc2d58b2c54a": {
            "type": "BiteBanana",
            "startTimestamp": "2018-331T04:00:00",
            "parameters": {
                "biteSize": 7.0
            }
        },
        "5e1caea5176cfc2d58b2c54b": {
            "type": "PeelBanana",
            "startTimestamp": "2018-331T04:00:00",
            "parameters": {
                "peelDirection": "fromStem"
            }
        }
    }
}


CLI JSON UPLOAD PLAN FORMAT SAMPLE FILE (No unique ID for activity instances):  

{
    "adaptationId": "5df16e65a920f467637bac3a",
    "endTimestamp": "2018-331T00:00:00",
    "name": "example_plan",
    "startTimestamp": "2018-332T00:00:00",
    "activityInstances": [
	  {
  	      "type": "BiteBanana",
  	      "parameters": {
      	          "biteSize": 7.0
  	      },
  	      "startTimestamp": "2018-331T04:00:00"
	  },
        {
            "type": "PeelBanana",
            "parameters": {
                "peelDirection": "fromStem"
            },
  	     "startTimestamp": "2018-331T04:00:00"
	  }
    ]
}

CLI JSON APPEND ACTIVITY INSTANCES FORMAT SAMPLE FILE

[
    {
        "type": "BiteBanana",
        "parameters": {
      	      "biteSize": 7.0
        },
        "startTimestamp": "2018-331T04:00:00"
    },
    {
        "type": "PeelBanana",
        "parameters": {
            "peelDirection": "fromStem"
        },
        "startTimestamp": "2018-331T04:00:00"
    }
]

QUERY AN ACTIVITY TYPE FOR AN ADAPTATION OUTPUT SAMPLE:
 
{
    "parameters": {
        "peelDirection": {
            "type": "string"
        }
    },
    "defaults": {
        "peelDirection": "fromStem"
    }
}

