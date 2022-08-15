## Introduction

This guide explains how to use the command expansion service with the latest version of Aerie. 

The command expansion service allows you to generate commands from activity information within an Aerie Plan. With this service, you can create custom logic that can be assigned to an activity_type. This custom logic will be used by Aerie to generate the commands. Your custom logic will require some pre-generated libraries provided by the command expansion service. An IDE will be used to write your custom logic.


### Prerequisites

* An AMPCS Command Dictionary
* Mission Model

### Steps

1. Upload a Command Dictionary and retrieve the command_libary.ts file
2. Select an activity_type to generate the activity_library.ts file
3. Setup an IDE to start writing custom logic
4. Upload the custom logic
5. Create an Expansion Set 
6. Expand the plan with the Expansion Set
7. Retrieve the generated commands

Continue to [Upload and Generate Command Typescript Library](https://github.com/NASA-AMMOS/aerie/wiki/Upload-and-Generate-Command-Library-File)