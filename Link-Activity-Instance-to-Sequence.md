Once a sequence is created, you can link activity instances to the sequence. Linking activity instances to a sequence specifies that that activity's commands should be included in the sequence.

Linking an activity to a sequence is a simple API call

```graphql
mutation LinkActivityToSequence(
    $seqId: String!
    $simulationDatasetId: Int!
    $activityInstanceId: Int!
) {
    insert_sequence_to_activity_instance_one(object: {
        seq_id: $seqId
        activity_instance_id: $activityInstanceId
        simulation_dataset_id: $simulationDatasetId
    }) {
        seq_id
    }
}
```

Note: An activity instance can only be associated with one sequence

Continue to [Retrieve SeqJson Serialization of Sequence](https://github.com/NASA-AMMOS/aerie/wiki/Retrieve-SeqJson-Serialization-of-Sequence)