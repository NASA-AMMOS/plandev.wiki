Once Aerie services are installed on a mission server the Aerie planning web application will be available, which provides a graphical user interface to create, view, update and delete adaptations and plans. This section will refer to the demo instance of the UI available at:  
https://aerie-develop.jpl.nasa.gov

## Uploading Adaptations

Adaptations can be uploaded to the adaptation service through the UI. To navigate to the [adaptations page](https://aerie-develop.jpl.nasa.gov/#/adaptations), click  the `Adaptations` icon on the on the left navigation bar. Once an [adaptation jar](https://github.jpl.nasa.gov/MPS/aerie/wiki/Developing-an-Adaptation) is prepared, it can be uploaded to the adaptation service with a name, version, mission and owner. The name and version must match (in case and form) the name and version specified in the adaptation. 

For example, if the adaptation is defined in code as  
`@Adaptation(​​name=​"Banananation", v​ersion​="0.0.1")`, then the name field must be entered as `Banananation` and the version as `0.0.1`. Once the adaptation is uploaded it will be listed in the table shown in Figure 1. Adaptations can be deleted from this table using the context menu by right clicking on the adaptation. 

![](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/UserGuideImages/fig%202.png)  
*Figure 1: UI for creating new adaptations, and viewing a table of existing adaptations available in the adaptation service.*

## Creating Plans 

To navigate to the [plans page](https://aerie-develop.jpl.nasa.gov/#/plans), click the `Plans` icon on the left navigation bar. Users can use the left panel to create new plans associated with any adaptation in the adaptation service. A start and end date has to be specified to create a plan.
Existing plans are listed in the table on the right. In the future there will be search and filter capabilities to facilitate finding plans. Use right click on the table to reveal a drop down menu to delete and view plans. 

![](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/UserGuideImages/fig%203.png)
*Figure 2 - Create plans and view existing plans.*

## View and Edit Plans

Once a user clicks on an existing plan, they can view contents, add remove activity instances, edit activity instance parameters in the plan. Plan view is split into the following four panels:
* Plan schedule visualization
* Plan Simulation visualization
* Activity Instances list 
* Side menu containing
* Activity Dictionary
* Activity instance details 

In the side menu panel, the activity dictionary is displayed. Once a type or instance is selected, users can view details such as metadata and parameters by turning the arrow keys down. Activities can be dragged into the timeline from the activity dictionary. Once instances are added they will appear in the Activity Instances list panel. 

![](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/UserGuideImages/fig%204.png)
Figure 3: Default panels in Merlin Planning UI. 

When a user clicks on an activity instance in the plan, the form to update activity parameters and start time will appear on the rightmost panel as shown in figure 5. Users can use this form view to remove instances from the plan. 

![](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/UserGuideImages/fig%205.png)
Figure 4: When an activity instance in plan is selected, its details will appear in the right most panel. 


Aerie UI provides a flexible arrangement where users can hide any of these panels by simply dragging dividers vertically. In Figure 6 this feature of the UI is illustrated. 


![](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/UserGuideImages/fig%206.png)
Figure 5: The bottom panels are dragged to the top edge completely leaving only one panels in view. 
	
Note that the existing planning UI is missing key information including but not limited to activity decomposition, activity constraints, global plan constraints, and scheduling rules. Once the Aerie backend provides mature simulation and scheduling capabilities, these UI elements will be revisited. 

