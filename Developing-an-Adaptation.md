An adaptation defines a **mission model**, giving the behavior of any measurable mission resources, and a set of **activity types**, defining the ways in which a plan may influence mission resources. We recommend forking the [adaptation template](https://github.jpl.nasa.gov/Aerie/adaptation-template) ([v0.6.1](https://github.jpl.nasa.gov/Aerie/adaptation-template/tree/v0.6.1)) to get started.


## `package-info.java`
An adaptation must contain, at the very least, a `package-info.java` containing annotations that describe the highest-level features of the adaptation. For example:

```java
// banananation/package-info.java
@Adaptation(model = Mission.class)
@WithActivityType(BiteBananaActivity.class)
@WithActivityType(PeelBananaActivity.class)
@WithActivityType(ParameterTestActivity.class)
@WithMappers(BasicValueMappers.class)
package gov.nasa.jpl.aerie.banananation;

import gov.nasa.jpl.aerie.banananation.activities.BiteBananaActivity;
import gov.nasa.jpl.aerie.banananation.activities.ParameterTestActivity;
import gov.nasa.jpl.aerie.banananation.activities.PeelBananaActivity;
import gov.nasa.jpl.aerie.contrib.serialization.rulesets.BasicValueMappers;
import gov.nasa.jpl.aerie.merlin.framework.annotations.Adaptation;
import gov.nasa.jpl.aerie.merlin.framework.annotations.Adaptation.WithActivityType;
import gov.nasa.jpl.aerie.merlin.framework.annotations.Adaptation.WithMappers;
```

This `package-info.java` identifies the top-level class representing the mission model, and registers activity types that may interact with the mission model. Merlin processes these annotations at compile-time, generating a set of boilerplate classes which take care of interacting with the Aerie platform.

The `@WithMappers` annotation informs the annotation processor of a set of serialization rules for activity parameters of various types; the [`BasicValueMappers`](https://github.jpl.nasa.gov/Aerie/aerie/blob/develop/contrib/src/main/java/gov/nasa/jpl/aerie/contrib/serialization/rulesets/BasicValueMappers.java) ruleset covers most primitive Java types. Mission modelers may also create their own rulesets, specifying rules for mapping custom value types. If multiple `@WithMappers` annotations are specified, and multiple mappers apply to the same type, mappers found in earlier instances of the annotation will take precedence. For more information on allowing custom values, see [value mappers](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers#value-mappers).


## `Mission.java`
The top-level mission model is responsible for defining all of the mission resources and their behavior when affected by activities. Of course, the top-level model may delegate to smaller, more focused models based on the needs of the mission. The top-level model is received by activities, however, so it must make accessible any resources or methods to be used therein.

```java
// banananation/Mission.java
public class Mission extends Model {
  public final AdditiveRegister fruit;
  public final AdditiveRegister peel;
  public final Register<Flag> flag;

  public Mission(final Registrar registrar) {
    super(registrar);

    this.flag = Register.create(registrar.descend("flag"), Flag.A);
    this.peel = AdditiveRegister.create(registrar.descend("peel"), 4.0);
    this.fruit = AdditiveRegister.create(registrar.descend("fruit"), 4.0);
  }
}
```

In this case, all resources are registered by the sub-models constructed by `Mission`. In general, resources are declared using one of the overloads of [`Registrar#resource`](https://github.jpl.nasa.gov/pages/Aerie/aerie/0.6.1/javadoc/gov/nasa/jpl/aerie/merlin/framework/Registrar.html#resource(java.lang.String,gov.nasa.jpl.aerie.merlin.framework.RealResource)).

A model may also express autonomous behaviors, where a discrete change occurs in the system outside of an activity's effects. A **daemon task** can be used to model these behaviors. Daemons are spawned at the beginning of any simulation, and may perform the same effects as an activity. Daemons are registered using the [`Registrar#daemon`](https://github.jpl.nasa.gov/pages/Aerie/aerie/0.6.0/javadoc/gov/nasa/jpl/aerie/merlin/framework/Registrar.html#daemon(java.lang.String,java.lang.Runnable)) method.


## Activity types
An **activity type** defines a simulated behavior that may be invoked by a planner, separate from the autonomous behavior of the mission model itself. Activity types may define **parameters**, which are filled by a planner and provided to the activity upon execution. Activity types may also define **validations** for the purpose of informing a planner when the parameters they have provided may be problematic.

```java
// banananation/activities/PeelBananaActivity.java
@ActivityType("PeelBanana")
public final class PeelBananaActivity {
  private static final double MASHED_BANANA_AMOUNT = 1.0;

  @Parameter
  public String peelDirection = "fromStem";

  @Validation("peel direction must be fromStem or fromTip")
  public boolean validatePeelDirection() {
    return List.of("fromStem", "fromTip").contains(this.peelDirection);
  }

  public final class EffectModel extends Task {
    public void run(final Mission mission) {
      if (peelDirection.equals("fromStem")) {
        mission.fruit.subtract(MASHED_BANANA_AMOUNT);
      }
      mission.peel.subtract(1.0);
    }
  }
}
```

Merlin automatically generates parameter serialization boilerplate for every activity type defined in the adaptation's `package-info.java`. Moreover, the generated `Model` base class provides helper methods for spawning each type of activity as children from other activities.


## Uploading an Adaptation
In order to use an adaptation to simulate a plan on the Aerie platform, it must be packaged as a JAR file with all of its non-Merlin dependencies bundled in. The [template adaptation](https://github.jpl.nasa.gov/Aerie/adaptation-template) provides this capability out of the box, so long as your dependencies are specified with Gradle's `implementation` dependency class. The built adaptation JAR can be uploaded to Aerie through the Aerie web UI.