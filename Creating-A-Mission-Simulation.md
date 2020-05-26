## Creating a Mission Simulation

In order to create a simulation with Merlin framework, users have to create a Java build system declaring merlin-sdk.jar as a dependency. The latest .jar files for Aerie can be found at [Artifactory](https://cae-artifactory.jpl.nasa.gov/artifactory/webapp/#/artifacts/browse/tree/General/general-develop/gov/nasa/jpl/ammos/mpsa/aerie) (must be logged in to Artifactory). For installation guides please refer to the [Aerie Product Guide](https://github.jpl.nasa.gov/MPS/aerie/wiki/Product-Guide).
    
Note that mission adaptation is going to be built as a package that will be consumed by the Aerie adaptation service. An adaptation java file has to declare all Activity Types, States and System Models as part of the adaptation. Each java file that contains these entities should be imported at the beginning of the adaptation java file as shown below:

```ruby
package ​gov.nasa.jpl.ammos.mpsa.aerie.sampleAdaptation;
import gov.nasa.jpl.ammos.mpsa.aerie.sampleAdaptation.activities.SomeActivity;
import​ gov.nasa.jpl.ammos.mpsa.aerie.sampleAdaptation.activities.AnotherActivity;
...
import gov.nasa.jpl.ammos.mpsa.aerie.sampleAdaptation.state.AllStates;
...
import ​gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.MerlinAdaptation;
import​ gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.activities.ActivityMapper;
import​ gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.activities.CompositeActivityMapper;
import​ gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.annotations.Adaptation;
import​ gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.spice.SpiceLoader;
import gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.states.StateContainer;
import ​java.util.Map;
```

Once all parts of the adaptation are imported, along with Merlin SDK ​dependencies, an adaptation java file can be created as a class that implements​ `​MerlinAdaptation` ​​interface. The `​MerlinAdaptation` interface requires two methods. The first required method, `getActivityMapper()`, ​allows creating Activity instance objects from their type during a simulation run. The second method creates instances of states that will be tracked over the course of a simulation.

```java
@Adaptation(​​name=​"Banananation", v​ersion​="0.0.1") 
public class S​ampleAdaptation ​implements MerlinAdaptation{
  p​rivate ​​final ​ActivityMapper activityMapper = n​ew​CompositeActivityMapper(
    Map.of(
      "SomeActivity", n​ew SomeActivity$$ActivityMapper(),  
      "AnotherActivity", new AnotherActivity$$ActivityMapper(),
    )
  );
    
  @Override  
  public ​ActivityMapper g​etActivityMapper​() {
    return​ activityMapper; 
  }
    
  ​@Override  
  ​public ​StateContainer c​reateStateModels​() {
    return​ n​ew​ AllStates(); 
  }

  static​{ SpiceLoader.​loadSpice​();} 
}
```

Once an adaptation is built, it can be loaded to an adaptation service that enables other services to inquire and use the contents of the adaptation.
