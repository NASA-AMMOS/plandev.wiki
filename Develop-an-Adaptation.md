Aerie adaptations need to produce an adaptation jar file to create plans with and to be used in a simulation. An Aerie adaptation has to point to the Aerie SDK jar file as a java library. Aerie SDK jar file is available in JPL [Artifactory](https://cae-artifactory.jpl.nasa.gov/) at this [location](https://cae-artifactory.jpl.nasa.gov/artifactory/webapp/#/artifacts/browse/tree/General/general-develop/gov/nasa/jpl/ammos/mpsa/aerie/aerie-develop.tar.gz) 

Note that you need to log in through the web interface of the Artifactory to reach the download link. Decompress the file to your desired location. Once decompressed, merlin-sdk.jar is available under merlin-sdk folder. 
Follow your Java IDEs instructions to point to this jar file as a java library source for your development project. 

Any adaptation has to provide an adaptation class similar to the following:

```java 
package gov.nasa.jpl.example;

import gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.MerlinAdaptation;
import gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.SimulationState;
import gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.activities.ActivityMapper;
import gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.annotations.Adaptation;
import gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.states.interfaces.State;
import gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.time.Instant;
import gov.nasa.jpl.example.states.StateModel;

import java.util.Map;

@Adaptation(name="example", version="0.1")
public class ExampleAdaptation implements MerlinAdaptation {

    @Override
    public ActivityMapper getActivityMapper() {
        return null;
    }

    @Override
    public SimulationState newSimulationState(Instant instant) {
        return new SimulationState() {
            StateModel model = new StateModel(instant);

            @Override
            public void applyInScope(Runnable runnable) {
                StateModel.modelRef.setWithin(model, runnable::run);
            }

            @Override
            public Map<String, State<?>> getStates() {
                return model.getStateMap();
            }
        };
    }
}

```` 