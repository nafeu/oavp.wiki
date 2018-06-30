Used for capturing any input which exhibits sudden pulses which then immediately begin tapering off and down towards inactivity.

Useful for visualizing steady beats, metronomes, clocks, etc.

#### Action

On **pulse**, sets `value` to `1.0` and decreases to `0.0` at given `duration` and `easing`

#### setupSketch()

```java
entities.addPulser("example")
  .duration(1.0) // 1 second
  .easing(Ani.LINEAR); // Linear easing;
```

#### updateSketch()

```java
entities.getPulser("example").pulse();

```

Or it can be paired with a boolean `trigger` to pulse if `true`:

```java
entities.getPulser("example").pulseIf(trigger);

```

#### drawSketch()

```java
float value = entities.getPulser("example").getValue();
// Do something with 'value'
```

---

### More Examples:

...