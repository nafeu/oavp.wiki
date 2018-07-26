Used for capturing any input which exhibits sudden pulses.

Useful for visualizing steady beats, metronomes, clocks, etc.

#### Options

|Name|Type|Default|Setter|Description|
|-|-|-|-|-|
| duration | float | `1` | `duration(float seconds)` | Time (in seconds) it takes for `value` to return to `0` after a pulse |
| easing | Easing | `Ani.LINEAR` | `easing(Easing easing)` | Easing function defined by object from the Ani library |

#### Action

On `pulse()`, sets `value` to `1.0` and begins decreasing towards `0.0`

On `pulseIf(boolean trigger)`, sets `value` to `1.0` and begins decreasing towards `0.0` if `trigger` is `true`

#### setupSketch()

```java
entities.addPulser("example");
```

#### updateSketch()

```java
entities.getPulser("example").pulseIf(analysis.isBeatOnset());

```

#### drawSketch()

```java
float value = entities.getPulser("example").getValue();
// Do something with 'value'
```

#### References
- [Analysis](https://github.com/nafeu/oavp/wiki/Analysis)
- [Ani Easing Cheatsheet](http://www.looksgood.de/libraries/Ani/Ani_Cheat_Sheet.pdf)

---

### More Examples:

...