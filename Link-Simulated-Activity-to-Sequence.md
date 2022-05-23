Once a sequence is created, you can link simulated activities to the sequence. Linking simulated activities to a sequence specifies that that activity's commands should be included in the sequence.

Linking an activity to a sequence is a simple API call

```graphql
mutation LinkSimulatedActivityToSequence(
    $seqId: String!
    $simulationDatasetId: Int!
    $simulatedActivityId: Int!
) {
    insert_sequence_to_simulated_activity_one(object: {
        seq_id: $seqId
        simulated_activity_id: $simulatedActivityId
        simulation_dataset_id: $simulationDatasetId
    }) {
        seq_id
    }
}
```

Note: A simulated activity can only be associated with one sequence

Continue to [Retrieve SeqJson Serialization of Sequence](https://github.com/NASA-AMMOS/aerie/wiki/Retrieve-SeqJson-Serialization-of-Sequence)