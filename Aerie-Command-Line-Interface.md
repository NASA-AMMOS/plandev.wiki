# Aerie Command Line Interface for Planning and Simulation
Aerie command line interface for planning allows manipulation of plans in batch using the commands listed below. In order to use the command line interface users have run Aerie on their localhost, where the end points are hardcoded in an Aerie config file. In the future, CLI can be configured to point to any host machine that CLI has to make requests to. At that point, aerie services can run anywhere, and the CLI will work from any other machine as long as it has the proper host configured. Example input/output JSON is given in the [appendix](https://github.jpl.nasa.gov/MPS/aerie/wiki/User-Guide-Appendix) for reference.
 
The commands given below are written assuming the CLI can be run by the command:

```sh
merlin-cli
```

### Create a single adaptation
Create an adaptation from a JAR file and metadata, returns an adaptation ID. 
```sh
merlin-cli --create-adaptation <path-to-adaptation-jar> name=<name> version=<version> mission=<mission> owner=<owner>
```

### Query all adaptations
Returns a list of all adaptations indexed by adaptation ID.  
```sh
merlin-cli --list-adaptations
```

### Query adaptation metadata
Returns metadata of an adaptation specified with ID.  
```sh
merlin-cli -a <adaptation-id> --view-adaptation
```

### Query all activity types in an adaptation
Returns a list of activity types indexed by activity type name. For each activity type, parameter names and types as well as default values are given.
```sh
merlin-cli -a <adaptation-id> --activity-types
```

### Query an activity type in an adaptation
Returns a list of parameters as well as their default values for an activity type specified by ID. 
```sh
merlin-cli -a <adaptation-id> --activity-type <activity-type-id>
```

### Query activity type parameters
Returns a list of activity type parameters for a given activity type within an adaptation, both specified by ID. 
```sh
merlin-cli -a <adaptation-id> --activity-type-parameters <activity-type-id>
```

### Delete an adaptation
Remove an adaptation specified by ID from the adaptation service. 
```sh
merlin-cli -a <adaptation-id> --delete-adaptation
```

### Create a plan
Create a plan by uploading a plan JSON file. The JSON should contain all required fields including adaptation ID, plan name, start timestamp and end timestamp (YYYY-DDDThh:mm:ss). Adaptation ID must be for a valid adaptation, and activity instances must be valid according to the adaptation.
```sh
merlin-cli --create-plan <path-to-plan-json>
```

### Query plans
Returns a list of existing plans indexed by plan ID. 
```sh
merlin-cli --list-plans
```

### Query an activity instance
Given a plan and activity instance ID, return activity instance metadata and parameter list.
```sh
merlin-cli -p <plan-id> --display-activity <activity-instance-id>
```

### Update plan metadata
Update plan metadata via key/value pairs. Valid fields are: `adaptationId`,  `startTimestamp`, `endTimestamp`, `name`.
```sh
merlin-cli -p <plan-id> --update-plan <field>=<value>
```

### Update an activity instance
Update any attribute of an activity instance specified by unique ID.  Note that activity instance parameters cannot be updated this way. Valid fields are: `startTimestamp` and `name`.
```sh
merlin-cli -p <plan-id> --update-activity <field>=<value>
```

### Delete an activity instance
Delete an activity instance from a plan by ID.
```sh
merlin-cli -p <plan-id> --delete-activity <activity-instance-id>
```

### Delete a plan
Delete a plan specified by ID.  
```sh
merlin-cli -p <plan-id> --delete-plan
```

### Update plan from a file
Upload a JSON file containing fields of a plan to be updated. All fields except adaptation ID may be updated this way. Any fields that are left out will remain unchanged. Note that individual activity instances cannot be updated this way, and including any activity instances in the plan update JSON will replace the current activity instance set with them.
```sh
merlin-cli -p <plan-id> --update-plan-from-file <path-to-json>
```

### Append activity instances to a plan by file upload
This action will retain activity instances in the plan, but add all new activity instances specified by a JSON file.
```sh
merlin-cli -p <plan-id> --append-activities <path-to-json>
```

### Download a plan JSON
Download plan in a JSON file format. Note that a downloaded plan JSON is different from the format for creating a plan in that activity instances are given as a map indexed by activity ID instead of a list.
```sh
merlin-cli -p <plan-id> --download-plan <output-path>
```

### Simulate a plan
Kick off a simulation of a plan by ID, with results written to a file. Note that the local version of this command currently ignores the output path, and instead prints results to the console.
```sh
merlin-cli -p <plan-id> --simulate <output-path>
```

### Convert an APGen APF file to a Merlin JSON Plan file
APF files can be converted to Merlin input JSON file format. The action requires specifying a path to the APGEN adaptation `.aaf` files. 
```sh
merlin-cli --convert-apf <path-to-apf-file> <output-path> <path-to-apgen-adaptation-directory>
```