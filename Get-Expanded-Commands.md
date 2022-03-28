

```
query getAllExpandedCommands {
  activity_instance_commands(where: { expansion_run: { id: { _eq: 1 } } }) {
    commands
    activity_instance_id
  }
}
```

```
query getCommandsByActivityInstance {
  activity_instance_commands(where: { activity_instance_id: { _eq: 2 } }) {
    commands
  }
}
```