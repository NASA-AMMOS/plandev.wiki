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


# Merlin Activity Plans 
Aerie provides a  "plan service" that manages a repository of plans. Access to this repository is mediated by a REST-based interface exposed by the service. The repository itself is currently implemented with MongoDB.
The repository of plans may be queried for a list of all plans, and new plans may be added to the repository. Existing plans may be retrieved in full, replaced in full or in part, or deleted in full. The list of activities in a plan may be appended to (by creating a new activity) and retrieved in full. Individual activities in a plan may be retrieved in full, replaced in full or in part, and deleted in full.

Operations on plans are validated to ensure consistency with the adaptation-specific activity model with which they are associated. Stored plans shall contain activities whose parameter names and types are defined by the associated activity type.

## Plan Data composition
The plan repository contains a set of JSON-style documents with the following top-level attributes:
id: A database-specific unique key identifying the plan.
adaptationId: A database-specific foreign key identifying the adaptation that the plan was built against.
name: A user-meaningful string specifying the name of the plan.
startTimestamp: A DOY-style timestamp describing the instant at which the plan is considered to be applicable (e.g. “2020-198T01:23:45”).
endTimestamp: A DOY-style timestamp describing the instant at which the plan is considered no longer to be applicable.
activityInstances: A list of activity instances which comprise the plan.
A plan is conceptually composed of activity instances. Each activity instance has the following attributes:
id: A database-specific foreign key identifying the type of activity this instance represents.
type: A string denoting the name of the activity type of this activity instance.
startTimestamp: A timestamp describing the instant at which this activity instance is considered to begin.
parameters: A map from parameter name to parameter value specifying the fine-grained behavior of this activity instance
The behavior of an activity may be parametrized on some user input. These parameters are specified as part of an activity instance, and may recursively contain further parameter data. Each parameter may be an arbitrary JSON document, but their structure should match that expected by the parameter definition in the associated adaptation.
For more information on how activity Instances are declared in a plan, refer to the Activity Instance SIS at charlie web, Collection 298416 and Document 2579270. 

# Merlin Command Line Interface for Planning
Merlin command line interface for planning allows manipulation of plans in batch using the commands listed below. In order to use the command line interface users have run Aerie on their localhost, where the end points are hardcoded in an Aerie config file. In the future, CLI can be configured to point to any host machine that CLI has to make requests to. At that point, aerie services can run anywhere, and the CLI will work from any other machine as long as it has the proper host configured.
 
The commands given below are written assuming the CLI can be run by the command:

**merlin-cli**

Example input/output JSON is given in the appendix for reference.

Create an adaptation: Create an adaptation from a JAR file and metadata, returns an adaptation ID. 
**merlin-cli --create-adaptation <path-to-adaptation-jar> name=<name> version=<version> mission=<mission> owner=<owner>**

Query adaptations: Returns a list of all adaptations indexed by adaptation ID.  
**merlin-cli --list-adaptations**

Query adaptation metadata: Returns metadata of an adaptation specified with ID.  
**merlin-cli -a <adaptation-id> --view-adaptation**

Query activity types in an adaptation:  Returns a list of activity types indexed by activity type name. For each activity type, parameter names and types as well as default values are given.
**merlin-cli -a <adaptation-id> --activity-types**

Query an activity type in an adaptation: Returns a list of parameters as well as their default values for an activity type specified by ID. 
**merlin-cli -a <adaptation-id> --activity-type <activity-type-id>**

Query activity type parameters: Returns a list of activity type parameters for a given activity type within an adaptation, both specified by ID. 
**merlin-cli -a <adaptation-id> --activity-type-parameters <activity-type-id>**

Delete an adaptation:  Remove an adaptation specified by ID from the  adaptation service. 
**merlin-cli -a <adaptation-id> --delete-adaptation**

Create a plan: Create a plan by uploading a plan JSON file. The JSON should contain all required fields including adaptation ID, plan name, start timestamp and end timestamp (yyyy-dddThh:mm:ss). Adaptation ID must be for a valid adaptation, and activity instances must be valid according to the adaptation.
**merlin-cli --create-plan <path-to-plan-json>**

Query plans: Returns a list of existing plans indexed by plan ID. 
**merlin-cli --list-plans**

Query an activity instance: Given a plan and activity instance ID, return activity instance metadata and parameter list.
**merlin-cli -p <plan-id> --display-activity <activity-instance-id>**

Update plan metadata: Update plan metadata via key/value pairs:
**merlin-cli -p <plan-id> --update-plan <field>=<value>**

Valid fields are: adaptationId,  startTimestamp, endTimestamp, name

Update an activity instance:  Update any attribute of an activity instance specified by unique ID.  Note that activity instance parameters cannot be updated this way.
**merlin-cli -p <plan-id> --update-activity <field>=<value>**

Valid fields are: startTimestamp, name

Delete an activity instance:  Delete an activity instance from a plan by ID.
**merlin-cli -p <plan-id> --delete-activity <activity-instance-id>**

Delete a plan: Delete a plan specified by id.  
**merlin-cli -p <plan-id> --delete-plan**

Update plan from a file:  Upload a JSON file containing fields of a plan to be updated. All fields except adaptation ID may be updated this way. Any fields that are left out will remain unchanged. Note that individual activity instances cannot be updated this way, and including any activity instances in the plan update JSON will replace the current activity instance set with them.
**merlin-cli -p <plan-id> --update-plan-from-file <path-to-json>**

Append activity instances to a plan by file upload: This action will retain activity instances in the plan, but add all new activity instances specified by a JSON file.
**merlin-cli -p <plan-id> --append-activities <path-to-json>**

Download a plan JSON: Download plan in a JSON file format. Note that a downloaded plan JSON is different from the format for creating a plan in that activity instances are given as a map indexed by activity ID instead of a list.
**merlin-cli -p <plan-id> --download-plan <output-path>**

Simulate a plan: Kick off a simulation of a plan by ID, with results written to a file. Note that the local version of this command currently ignores the output path, and instead prints results to the console.
**merlin-cli -p <plan-id> --simulate <output-path>**

Convert an APGen APF file to a Merlin JSON Plan file:  APF files can be converted to Merlin input JSON file format. The action requires specifying a path to the APGEN adaptation .aaf files. 
merlin-cli --convert-apf <path-to-apf-file> <output-path> <path-to-apgen-adaptation-directory>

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

