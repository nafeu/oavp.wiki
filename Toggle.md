Basic on/off switch entity

#### Options

|Name|Type|Default|Setter|Description|
|-|-|-|-|-|
| duration | float | `1` | `duration(float seconds)` | Time (in seconds) it takes for `value` to rotate to new target |
| easing | Easing | `Ani.LINEAR` | `easing(Easing easing)` | Easing function defined by object from the Ani library |

#### Action

On `toggle()`, Toggles `value` between `0` and `1`.

On `toggleIf(boolean trigger)`, Toggles `value` between `0` and `1` if `trigger` is `true`.

On `softToggle()`, Toggles `value` between `0.0` and `1.0` in given `duration` and `easing`.

On `softToggleIf(boolean trigger)`, Toggles `value` between `0.0` and `1.0` in given `duration` and `easing` if `trigger` is `true`.

#### setupSketch()

```java
entities.addToggle("example");
```

#### updateSketch()

```java
entities.getToggle("example").toggleIf(analysis.isBeatOnset());
```

#### drawSketch()

```java
float value = entities.getToggle("example").getValue();
// Draw something associated with the value
```

#### References
- [Analysis](https://github.com/nafeu/oavp/wiki/Analysis)
- [Ani Easing Cheatsheet](http://www.looksgood.de/libraries/Ani/Ani_Cheat_Sheet.pdf)

---

### More Examples:

#### Horizontal Logo Levels

```java
void setupSketch() {
  entities.addToggle("example");
}

void updateSketch() {

}

void drawSketch() {
  palette.reset(palette.flat.white, palette.flat.black, palette.flat.black, 2);

  visualizers
    .create().center().middle()
    .draw.centeredSvg("test-logo", 2)
    .next().center().middle()
    .moveBackward(20).moveRight(analysis.getLevel() * 50)
    .startStyle()
      .fillColor(palette.flat.blue, entities.getToggle("example").getValue())
      .draw.centeredSvg("test-logo", 2)
    .endStyle()
    .next().center().middle()
    .moveBackward(40).moveLeft(analysis.getLevel() * 50)
    .startStyle()
      .fillColor(palette.flat.red, entities.getToggle("example").getValue())
      .draw.centeredSvg("test-logo", 2)
    .endStyle()
    .done();
}
```