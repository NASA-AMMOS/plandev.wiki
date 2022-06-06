
As of Aerie 0.12.0, we have discussed with the JSON_Sequence_Format team that the bare minimum needed to generate SCMFS for Europa Clipper is below.

Mandatory Fields:

ID,
onboard_path,
onboard_name,

```
{
  "id": "seq_id",
  "metadata": {
    "onboard_path": "/eng",
    "onboard_name": "test.seq"
  },
  "steps": [
    {
      "args": ["fromBase"],
      "stem": "PEEL_BANANA",
      "time": {
        "tag": "00:05:00:000",
        "type": "COMMAND_RELATIVE"
      },
       "metadata": {}
      "type": "command"
    },
    {
      "args": [10,true],
      "stem": "PREPARE_LOAF",
      "time": {
        "tag": "2022-110T20:17:13:000",
        "type": "ABSOLUTE"
      },
      "metadata": {},
      "type": "command"
    },
    {
      "args": [],
      "stem": "BAKE_BREAD",
      "time": {
        "tag": "00:15:00:000",
        "type": "EPOCH_RELATIVE"
      },
      "metadata": {}
      "type": "command"
    }
  ]
}
```