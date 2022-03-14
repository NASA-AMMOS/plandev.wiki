Now it is time to start writing the expansion logic for the activity type. The recommended IDE is Visual Studio Code as a future Aerie service will be embedding this IDE as a web editor. Another option is IntelliJ but you will need the paid Ultimate version to use the typescript plugin.

Recommended IDE:
* Visual Studio Code: https://code.visualstudio.com/
* InteliJ: https://www.jetbrains.com/idea/

Setup:

1. Open a new project folder. You can create a new folder as your workspace
 
<img width="1792" alt="Screen Shot 2022-03-14 at 1 31 14 PM" src="https://user-images.githubusercontent.com/70245883/158256230-026205a7-4a3a-4727-80cd-867133fc3740.png">
 
 
2. Drag you <activity_library>.ts and <command_library>.ts into you project
 
 
<img width="1404" alt="Screen Shot 2022-03-14 at 1 35 00 PM" src="https://user-images.githubusercontent.com/70245883/158256720-02186497-83ef-4e83-9ea5-23f3103980e3.png">
 
 
3. Adjust <activity_library>.ts

For VSCode you will have to add `export {}` this to the top of <activity_library>.ts
 
 
<img width="976" alt="Screen Shot 2022-03-14 at 1 36 10 PM" src="https://user-images.githubusercontent.com/70245883/158256870-ba3ae235-c411-4e71-b89a-5579d1bf444b.png">

4. Create an expansion logic file. You can name it whatever you like. `ex. BakeBananaBreadExpansionLogic.ts`
5. Add the following below which is a boilerplate template

```
// This is the entry point for the expansion - name it whatever you want, it just has to be the default export
export default function CommandExpansion(
  // Everything related to this activity
  props: {
    activity: ActivityType;
  },
  // Injection of other relevant utilities
  context: Context
): ExpansionReturn {
  // Example of other relevant utilities
  context.warn(`Example Warning: this is a warning`);

  // Commands are fully strongly typed, and intellisense in the authoring editor will
  // guide users to write correct expansions
  return [
    // COMMAND_A(arg1)
    Subroutine(),
    // Commands without any arguments omit the ()
    // COMMAND_C
  ];
}

// You can break it into smaller logical/reusable chunks to make comprehension easier
function Subroutine() {
  return [
    //COMMAND_B(arg1,arg2)
  ];
}
```

## Writing

As you start typing in the editor, and notice that each command is validated type checked. This means as you write out your logic, the editor will ensure all commands are valid, and that each argument meets the requirements.

<img width="1261" alt="Screen Shot 2022-03-14 at 1 56 06 PM" src="https://user-images.githubusercontent.com/70245883/158259867-213ae4b3-a247-47e5-a6a8-c052598d830f.png">

 

