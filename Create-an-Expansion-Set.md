
**Introduction**

Based on your mission model and command dictionary, you have generated expansion logic mapped to activity types. You can create an expansion_set to compile all the different expansion logics into one structure that can be used to expand into commands.

But why the need for an "expansion_set"? Think of an "expansion_set" as a way of grouping expansion logic to different versions of mission models or command dictionaries. For example, say you have a mission model and command dictionary version 1. You have written expansion logic that uses commands from the command dictionary and knows how to execute them with the mission model. Then later the command dictionary or mission model is updated to version 2. The updates made will most likely be in new commands by adding or removing old unused ones. If your original expansion logic was created to only be compatible with the previous version of the command dictionary and mission model. This means you need to go through and rewrite/update your existing logic for all the activity_types. 

An alternative is that you can use this "expansion_set". This will allow you to copy over a set of logic into a new "expansion_set" without manually changing anything in your code. It will save on the rewrite and allow you to easily fix broken expansion logic that are not compatible anymore.

