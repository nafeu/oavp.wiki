#### Usage

On **pulse**, sets `value` to `1` and decreases to `0` at given `duration` and `easing`

#### setupSketch()

```java
entities.addAmplitude("example")
  .duration(1.0) // 1 second
  .easing(Ani.LINEAR); // Linear easing;
```

#### updateSketch()

```java
entities.getAmplitude("example").pulse();

```

Or it can be paired with a boolean `trigger` to pulse if `true`:

```java
entities.getAmplitude("example").pulseIf(trigger);

```

#### drawSketch()

```java
float value = entities.getAmplitude("example").getValue();
```

---

### More Examples:

...