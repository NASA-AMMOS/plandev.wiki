A **mission model configuration** enables mission modelers to set initial mission model values when running a simulation.
The example `foo-adaptation` contains a `Configuration` data class example to demonstrate how a simple configuration may be created.

## Setup

### Adaptation

The `foo-adaptation` example makes use of the `@WithConfiguration` annotation within `package-info.java`:

```java
@Adaptation(model = Mission.class)

@WithConfiguration(Configuration.class)
```

Where `Configuration` is a simple data class:

```java
public class Configuration {

    public final Double sinkRate;

    public Configuration(final Double sinkRate) {
        this.sinkRate = sinkRate;
    }

    public Configuration() {
        this(0.5);
    }
}
```

As long as a value mapper has been provided for a `Configuration` object (for example: `public static ValueMapper<Configuration> configuration()`), then the object will be correctly serialized/deserialized.

When the `@WithConfiguration` annotation is used, the model – defined within the `@Adaptation` annotation – must accept the configuration as a constructor argument.
See `Mission.java`:

```java
public Mission(final Registrar registrar, final Configuration config)
```

### Server

The `foo-adaptation` contains an example JSON file `foo-adaptation/src/test/resources/gov/nasa/jpl/aerie/fooadaptation/mission_config.json` that will correctly deserialize into a `Configuration` object:
```
{"sinkRate": 42.0}
```

In order to use a serialized (JSON) configuration object within a running merlin server the file must be mounted to `/usr/src/app/mission_config.json`.
When using a docker-compose file this would be accomplished with:
```
volumes:
    - <local_path_to_mission_config.json>:/usr/src/app/mission_config.json
```

#### Limitations & Future Work

Currently only one configuration per merlin server instance is possible.
Therefore, each adaptation must accept the same deserialized configuration object if the `@WithConfiguration` annotation is used.
Future work will focus on supporting front-end configuration selection.
The `mission_config.json` hardcoding should be considered an interim solution.

## Use

The mission model may use this configuration to set initial values, for example:

```java
this.sink = new Accumulator(0.0, config.sinkRate);
```
