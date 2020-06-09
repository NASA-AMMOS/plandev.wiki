## Creating a Mission Simulation
    
An adaptation java file has to declare all Activity Types, States and System Models as part of the adaptation. Each java file that contains these entities should be imported at the beginning of the adaptation java file as shown below:


An adaptation must be created as a java class that implements​ `​MerlinAdaptation` ​​interface. The `​MerlinAdaptation` interface requires two methods. The first required method, `getActivityMapper()`, ​allows creating Activity instance objects from their type during a simulation run. The second method creates instances of states that will be tracked over the course of a simulation.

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

Once an adaptation is built as a jar, including all dependencies, it can be loaded to an adaptation service that enables other services to inquire and use the contents of the adaptation.
