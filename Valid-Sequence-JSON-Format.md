
As of Aerie 0.12.0, we have discussed with the JSON_Sequence_Format team that the bare minimum needed to generate SCMFS for Europa Clipper is below.

Mandatory Fields:

ID,
onboard_path,
onboard_name,

```
{
      "id": "test0001",
      "metadata": {
        "onboard_name": "test.seq",
        "onboard_path": "/eng"
      },
      "steps": [
        {
          "type": "command",
          "stem": "REAS_TX_ENABLE",
          "args": [
            "DIS_CHIRP_DIS_RF",
            "DIS_CHIRP_DIS_RF"
          ],
          "time": {
            "type": "COMMAND_COMPLETE"
          },
          "metadata": {}
        },
        {
          "type": "command",
          "stem": "SEQ_VAR_CMD",
          "args": [
            "dynamic_2",
            2
          ],
          "time": {
            "tag": "2022-110T20:17:13.000",
            "type": "ABSOLUTE"
          },
          "metadata": {}
        },
        {
          "type": "command",
          "stem": "DDM_DMP_EHA_PERIODIC",
          "args": [
            "ALL",
            1,
            "AVS",
            2,
            "8 hz",
            3,
            62
          ],
          "time": {
            "tag": "00:05:00.000",
            "type": "COMMAND_RELATIVE"
          },
          "metadata": {}
        },
        {
          "type": "command",
          "stem": "AVS_SS_READ_CHECK_EMEM_NAND",
          "args": [
            10,
            10,
            10,
            0,
            10
          ],
          "time": {
            "tag": "00:15:00.000",
            "type": "EPOCH_RELATIVE"
          },
          "metadata": {}
        }
      ]
    }
```