Rhythm and tempo object used for syncronized pulses.

#### Options

|Name|Type|Default|Setter|Description|
|-|-|-|-|-|
| duration | float | none | `duration(float seconds)` | Time (in seconds) for a single beat, used to set `tempo` |
| tempo | float | `60` | `tempo(float bpm)` | Sets `tempo` in beats per minute |
| limit | int | `1000` | `limit(float bpm)` | Number of beats to occur in total |
| sensitivity | int | `100` | `sensitivity(int milliseconds)` | Time window (in milliseconds) for sensitivity of beat detection algorithm |

#### Action

On `start()`, initiates the rhythm.

On `update()`, applies beat detection algorithm.

On `onRhythm()`, returns `true` if currently on rhythm (hitting a beat) and `false` if not on rhythm.

#### setupSketch()

```java
entities.addRhythm("example")
  .start();
```

#### updateSketch()

```java
boolean trigger = entities.getRhythm("example").onRhythm();
// Update something using the 'trigger'

```

#### drawSketch()

```java
// Draw something associated with the triggered value
```

---

### More Examples:

#### Spinning Pulse Square

```java
void setupSketch() {
  entities.addRhythm("example")
    .start();

  entities.addPulser("example")
    .duration(0.5)
    .easing(Ani.QUAD_IN_OUT);
}

void updateSketch() {
  entities.getPulser("example").pulseIf(entities.onRhythm("example"));
}

void drawSketch() {
  palette.reset(palette.flat.black, palette.flat.white, 2);

  visualizers
    .create()
    .center().middle()
    .rotateClockwise(frameCount(0.5))
    .draw.basicSquare(oavp.width(0.5) * entities.getPulser("example").getValue())
    .done();
}
```