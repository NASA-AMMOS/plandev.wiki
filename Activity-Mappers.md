- To include: Documentation on `SerializedValue` for assistance with creating
custom Activity Mappers. We should expand on `ValueSchema` as well, though
we will likely want to change the way we approach the topic once we add support
for generating Activity Mappers that use custom Value Mappers.

## What is an Activity Mapper

An Activity Mapper is a Java class that implements the `ActivityMapper`
interface for the `ActivityType` being mapped. It is required that
each Activity Type in an adaptation have an associated Activity Mapper, to provide
provide several capabilities surrounding serialization/deserialization of activity instances.

The Merlin annotation processor can automatically generate activity mappers every activity type, even for those with custom-typed parameters (see [below](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers#value-mappers)), but if it is desirable to create a custom activity mapper the interface is described below.

## `ActivityMapper` Interface

The `ActivityMapper` interface is shown below:

```java
public interface ActivityMapper<Instance> {
  String getName();
  Map<String, ValueSchema> getParameters();
  Map<String, SerializedValue> getArguments(Instance activity);

  Instance instantiateDefault();
  Instance instantiate(Map<String, SerializedValue> arguments) throws TaskSpecType.UnconstructableTaskSpecException;

  List<String> getValidationFailures(Instance activity);
}
```

The first thing to notice is that the interface takes a type parameter (here called `Instance`). When implementing the `ActivityMapper` interface, an activity mapper must supply the `ActivityType` being mapped. With that in mind, each of the methods shown must be implemented as such:

- `getName()` returns the name of the activity type being mapped
- `getParameters()` provides the named parameter fields of the activity along with their corresponding `ValueSchema`, that describes their structure
- `getArguments(Instance activity)` provides the actual values for each parameter from a provided activity instance
- `instantiateDefault()` creates a default instance of the activity type without any values provided externally
- `instantiate(Map<String, SerializedValue> arguments)` constructs an instance of the activity type from a the provided arguments, if possible
- `getValidationFailures(Instance activity)` provides a list of reasons a constructed activity is invalid, if any.
Note that validation failures are different from instantiation errors. Validation failures occur when a constructed activity instance's parameters are outside acceptable range.

## `ValueSchema` Explained

The `getParameters()` method returns a `Map<String, ValueSchema>`. In this map should be a key for every parameter, with a `ValueSchema` describing the structure of that parameter. The `ValueSchema` class provides a set of values to be used for this purpose:

`ValueSchema.BOOLEAN` represents a boolean value
`ValueSchema.INT` represents an integer value
`ValueSchema.REAL` represents a real number, typically with a decimal part
`ValueSchema.STRING` represents a string of characters
`ValueSchema.DURATION` represents a duration value

In addition to these types, `ValueSchema` also provides some more complex types. These require parameters to describe their structure in more detail, so they are provided as methods:

`ValueSchema.ofSeries(ValueSchema value)` represents a list of a single type, described by the provided `ValueSchema`
`ValueSchema.ofStruct(Map<String, ValueSchema> map)` represents a structured value, containing named componenets, each with their own value, represented by the associated `ValueSchema` in `map`
`ValueSchema.ofVariant(Class<? extends Enum> enumeration)` represents an enumerated value, and requires the represented enumeration be provided

Using the described fields and methods of `ValueSchema`, any value's structure should be describable.

### Examples of ValueSchema

Below are a few examples of how `ValueSchema` might be used to describe some values:

`Integer` is described by `ValueSchema.INT`
`List<Double>` is described by `ValueSchema.ofSeries(ValueSchema.REAL)`
`Float[]` is described by `ValueSchema.ofSeries(ValueSchema.REAL)`

Note that the second and third examples are entirely different Java types, but are represented by the same `ValueSchema`. It is also important to take a look at a `Map` type, as it can be confusing at first how to represent its structure:

`Map<String, Integer>` is described by 
```
ValueSchema.ofStruct(
  Map.of(
    "keys": ValueSchema.ofSeries(ValueSchema.STRING),
    "values": ValueSchema.ofSeries(ValueSchema.INT)
  )
)
```

Here we are taking note of the fact that a `Map` is really just a list of keys and a list of values. As a final example, consider the custom type below:

```
public class CustomType {
  public int foo;
  public boolean bar;
  public List<String> biz
}
```

A variable of type `CustomType` has structure described by:

```
ValueSchema.ofStruct(
  Map.of(
    "foo": ValueSchema.INT,
    "bar": ValueSchema.BOOLEAN,
    "biz": ValueSchema.ofSeries(ValueSchema.STRING)
  )
)
```

## RETURN HERE

<!--
## Creating Activity Mappers

Even if one understands what an Activity Mapper should contain, it is another
challenge entirely to actually create one. In many cases, it may be enough to
simply have Merlin generate one for Activity Types. If this is the case,
`generateMapper` should be set to `true` in the `@ActivityType` annotation for the
Activity Type (this is set to `false` by default).

Currently, Merlin can generate Activity Mappers for Activity Types which contain
only supported parameter types. This means that for Activity Types containing
custom parameter types, adaptation engineers will need to supply custom activity
mappers (we are planning to add support for custom activity mappers in the future,
though some work by the adaptation engineer will still be required).
### Using Custom Parameter Types in Activity Types 
If a custom parameter type is needed in an Activity Type, a custom mapper must be created. This is a two step process:
1. Custom activity mapper must be created for the activity in which you want to add the custom parameter.
2. Custom value mapper has to be created.
To expedite the first mapper generation, adaptation engineers can rely on the automatic activity mapper generator by excluding the custom parameters in a first pass, and then manually edit the mapper to include the custom parameters. Entities with custom mappers should not include annotations to avoid conflict between automatic generation process.

To create a custom Activity Mapper, a Java class meeting the criteria for Activity
Mappers should be created. A skeleton for all Activity Mappers is given below:

```java
@ActivitiesMapped({ExampleActivity.class})
public class ExampleMapper implements ActivityMapper {

    @Override
    public Map<String, Map<String, ValueSchema>> getActivitySchemas() {
        ...
    }

    @Override
    public Optional<Activity> deserializeActivity(SerializedActivity serializedActivity) {
        ...
    }

    @Override
    public Optional<SerializedActivity> serializeActivity(Activity activity) {
        ...
    }
}
```

A custom Activity Mapper may be constructed from scratch, though one can get a
head start by generating a partial mapper for an Activity Type. To do this,
temporarily comment out any `@Parameter` annotations for custom parameters, and
add `generateMapper=true` to the `@ActivityType` annotation, then run the Merlin
annotation processor. This will generate a mapper for the Activity Type that
handles all supported parameter types. The adaptation engineer can then copy this 
generated mapper to their source folder and add logic for custom parameter types,
using the generated code as a guide. Note that when using this procedure, the
`@generated` annotation should be removed from the Activity Mapper, and the
temporary changes to the Activity Type should be removed.
-->

## Value Mappers

Regardless of whether you create custom activity mappers or let Merlin
generate them for you, you will likely find the need to work with a
`ValueMapper` at some point. In fact, generating activity mappers is made
quite simple by considering the fact that an activity instance is wholly
defined by its parameter values.

One of the most convenient things about using Value Mappers is the fact that
Merlin comes with them already defined for all basic types.
Furthermore, Value Mappers for combinations of types can easily
be created by passing one `ValueMapper` into another during instantiation.

Although we provide Value Mappers for basic types, it is
entirely acceptable to create custom Value Mappers for other types,
such as those imported from external libraries.
This can be done by writing a Java class which implements the
`ValueMapper` interface. Below is a Value Mapper for an apache `Vector3D` type as an example:

```java
public class Vector3DValueMapper implements ValueMapper<Vector3D> {

  @Override
  public ValueSchema getValueSchema() {
    return ValueSchema.ofSequence(ValueSchema.REAL);
  }

  @Override
  public Result<Vector3D, String> deserializeValue(final SerializedValue serializedValue) {
    return serializedValue
        .asList()
        .map(Result::<List<SerializedValue>, String>success)
        .orElseGet(() -> Result.failure("Expected list, got " + serializedValue.toString()))
        .match(
            serializedElements -> {
              if (serializedElements.size() != 3) return Result.failure("Expected 3 components, got " + serializedElements.size());
              final var components = new double[3];
              final var mapper = new DoubleValueMapper();
              for (int i=0; i<3; i++) {
                final var result = mapper.deserializeValue(serializedElements.get(i));
                if (result.getKind() == Result.Kind.Failure) return result.mapSuccess(_left -> null);

                // SAFETY: `result` must be a Success variant.
                components[i] = result.getSuccessOrThrow();
              }
              return Result.success(new Vector3D(components));
            },
            Result::failure
        );
  }

  @Override
  public SerializedValue serializeValue(final Vector3D value) {
    return SerializedValue.of(
        List.of(
            SerializedValue.of(value.getX()),
            SerializedValue.of(value.getY()),
            SerializedValue.of(value.getZ())
        )
    );
  }
}
```

Notice there are just 3 methods to implement for a `ValueMapper`.
The first is `getValueSchema()`, which should return a `ValueSchema`
describing the structure of the value being mapped (see [here](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers#valueschema-explained) for more info)

The next two methods are inverses of each other: `deserializeValue()` and `serializeValue()`. It is the job of `deserializeValue()` to take a `SerializedValue` and map it, if possible, into the mapper's supported value. Meanwhile, `serializeValue()` takes an instance of the mapper's supported value and turns it into a `SerializedValue`.

ADD BIT ABOUT SerializedValue OR LINK TO A SEPARARTE SECTION ABOUT IT

There are plenty of examples of value mappers over in the [contrib module](https://github.jpl.nasa.gov/Aerie/aerie/tree/develop/contrib/src/main/java/gov/nasa/jpl/aerie/contrib/serialization/mappers).

## Example Activity Mapper

Below is an example of an Activity Type and its Activity mapper for reference:

#### Activity Type
```java
@ActivityType(name=RunHeaters)
public class RunHeatersActivity {

    @Parameter
    public double heatDuration;

    @Parameter
    public int heatIntensity;

    @Override
    public void modelEffects() { ... }
}
```

#### Activity Mapper
```java
@ActivitiesMapped({RunHeatersActivity.class})
public class RunHeatersMapper implements ActivityMapper {

    // Instantiate a ValueMapper for each parameter of the RunHeater activity
    // These allow us to delegate to ValueMappers for parameter-specific work
    private static final ValueMapper<Double> mapper_heatDuration = new NullableValueMapper<>(new DoubleValueMapper());
    private static final ValueMapper<Integer> mapper_heatIntensity = new NullableValueMapper<>(new IntegerValueMapper());

    @Override
    public Map<String, Map<String, ValueSchema>> getActivitySchemas() {

        // Instantiate the Activity Schemas map
        Map<String, Map<String, ValueSchema>> activitySchemas = new HashMap<>();

        // Build the Activity Schema for the RunHeaters activity
        Map<String, ValueSchema> runHeatersSchema = new HashMap<>();
        runHeatersSchema.put("heatDuration", ValueSchema.DOUBLE);
        runHeatersSchema.put("heatIntensity", ValueSchema.INTEGER);

        // Populate the Activity Schemas map
        // Note that the Activity Type name is used for the Activity Schema map
        // instead of the Activity Type class
        activitySchemas.put("RunHeaters", runHeatersSchema);

        return activitySchemas;
    }

    @Override
    public Optional<Activity> deserializeActivity(SerializedActivity serializedActivity) {
        // If activity is not the supported type, return empty optional 
        if (!serializedActivity.getTypeName().equals("RunHeaters")) {
          return Optional.empty();
        }

        // Create the Activity Instance and set parameter values if present
        final var activity = new RunHeatersActivity();
        for (final var entry : serializedActivity.getParameters().entrySet()) {
            switch (entry.getKey()) {
                case "heatDuration":
                    activity.heatDuration = this.mapper_heatDuration.deserializeValue(entry.getValue()).getSuccessOrThrow();
                    break;
                case "heatIntensity":
                    activity.heatIntensity = this.mapper_heatIntensity.deserializeValue(entry.getValue()).getSuccessOrThrow();
                    break;
                default:
                    // Unexpected parameter key present, return empty optional
                    return Optional.empty();
            }
        }

        return Optional.of(activity);
    }

    @Override
    public Optional<SerializedActivity> serializeActivity(Activity activity) {

        // If activity is not suppoorted, return empty Optional
        if (!(activity instanceof RunHeatersActivity)) return Optional.empty();

        final RunHeatersActivity activity = (RunHeatersActivity)activity;

        final var parameters = new HashMap<String, SerializedValue>();
        parameters.put("heatDuration", this.mapper_heatDuration.serializeValue(activity.heatDuration));
        parameters.put("heatIntensity", this.mapper_heatIntensity.serializeValue(activity.heatIntensity));

        return Optional.of(new SerializedActivity(ACTIVITY_TYPE, parameters));
    }
}
```