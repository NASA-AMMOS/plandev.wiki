A **mission model configuration** enables mission modelers to set initial mission model values when running a simulation.
Configurations are tied to a plan, therefore each plan is able to define its own set of configuration parameters.
The example `banananation` contains a `Configuration` data class example to demonstrate how a simple configuration may be created.

## Setup

### Mission Model

The `banananation` example makes use of the `@WithConfiguration` annotation within `package-info.java`:

```java
@MissionModel(model = Mission.class)

@WithConfiguration(Configuration.class)
```

Where `Configuration` is a simple data class:

```java
public final record Configuration (int initialPlantCount, String initialProducer, Path initialDataPath) {

  public static final int DEFAULT_PLANT_COUNT = 200;
  public static final String DEFAULT_PRODUCER = "Chiquita";
  public static final Path DEFAULT_DATA_PATH  = Path.of("/etc/os-release");

  public static Configuration defaultConfiguration() {
    return new Configuration(DEFAULT_PLANT_COUNT, DEFAULT_PRODUCER, DEFAULT_DATA_PATH);
  }
}

```

As long as a value mapper has been provided for a `Configuration` object (for example: `public static ValueMapper<Configuration> configuration()`), then the object will be correctly serialized/deserialized.
To support a default configuration the mission model must define a forgiving configuration value mapper.
Using the `banananation` example, `ConfigurationValueMapper` interprets an empty configuration (`SerializedValue.of(Map.of())`) as a default configuration.
This value mapper also allows for the `initialDataPath` configuration parameter to be omitted in place of a default.
A relevant excerpt from `examples/banananation/src/main/java/gov/nasa/jpl/aerie/banananation/ConfigurationValueMapper.java`:
```java
  @Override
  public Result<Configuration, String> deserializeValue(final SerializedValue serializedValue) {
    final var map$ = serializedValue.asMap();
    if (map$.isEmpty()) return Result.failure("Expected map, got " + serializedValue);
    final var map = map$.orElseThrow();

    // Return a default configuration when deserializing a null serialized value
    if (map.isEmpty()) return Result.success(Configuration.defaultConfiguration());

    if (!map.containsKey("initialPlantCount")) return Result.failure("Expected field \"initialPlantCount\", but not found: " + serializedValue);
    final var plantCount$ = new IntegerValueMapper().deserializeValue(map.get("initialPlantCount"));
    if (plantCount$.getKind() == Result.Kind.Failure) return Result.failure(plantCount$.getFailureOrThrow());
    final var plantCount = plantCount$.getSuccessOrThrow();

    if (!map.containsKey("initialProducer")) return Result.failure("Expected field \"initialProducer\", but not found: " + serializedValue);
    final var producer$ = new StringValueMapper().deserializeValue(map.get("initialProducer"));
    if (producer$.getKind() == Result.Kind.Failure) return Result.failure(producer$.getFailureOrThrow());
    final var producer = producer$.getSuccessOrThrow();

    // Use a default data path parameter if this parameter is not present within the serialized value being deserialized
    final var dataPath$ = new PathValueMapper().deserializeValue(map.getOrDefault("initialDataPath", new PathValueMapper().serializeValue(Configuration.DEFAULT_DATA_PATH)));
    if (dataPath$.getKind() == Result.Kind.Failure) return Result.failure(dataPath$.getFailureOrThrow());
    final var dataPath = dataPath$.getSuccessOrThrow();

    return Result.success(new Configuration(
        plantCount,
        producer,
        dataPath));
  }
```

When the `@WithConfiguration` annotation is used, the model – defined within the `@MissionModel` annotation – must accept the configuration as a constructor argument.
See `Mission.java`:

```java
public Mission(final Registrar registrar, final Configuration config) {
  // ...
}
```

## Use

The mission model may use a configuration to set initial values, for example:

```java
this.sink = new Accumulator(0.0, config.sinkRate);
```
