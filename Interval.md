A multidimensional storage class for storing arrays of floats. The input `float[]` is considered to be a snapshot (ie. the snapshot of audio spectrum values at any moment in time).

In the **draw** loop, this allows you to draw the current snapshot of whatever you are observing, as well as an `n` length history of it's snapshots. Useful for meshes created out of audio spectrum values.

#### Options

|Name|Type|Default|Setter|Description|
|-|-|-|-|-|
| delay | int | `1` | `delay(int numFrames)` | Number of render frames to skip before updating |
| averageWeight | float | `1` | `averageWeight(float weight)` | Weight of averages when shifting values through the storage array |

#### Action

On `update(float snapshot)`, `update(float snapshot[])` and `update(boolean snapshot)`, shifts all the contents of the storage array one position to the right and puts the given snapshot data into first position. If snapshot is a boolean it converts it to `1.0` or `0.0`.

#### setupSketch()

```java
int intervalSize = 100;
int snapshotSize = 1;
entities.addInterval("example", intervalSize, snapshotSize);
```

#### updateSketch()

```java
entities.getInterval("example").update(analysis.getLevel());
```

#### drawSketch()

```java
OavpInterval interval = entities.getInterval("example");
for (int i = 0; i < interval.getIntervalSize()) {
  float snapshot[] = interval.getIntervalData(i);
  // Do something with 'snapshot[]'
}
```

#### References
- [Analysis](https://github.com/nafeu/oavp/wiki/Analysis)

---

### More Examples:

#### Spectrum Mesh

```java
void setupSketch() {
  entities.addInterval("spectrum", 30, analysis.getAvgSize());
}

void updateSketch() {
  entities.getInterval("spectrum").update(analysis.getSpectrum());
}

void drawSketch() {
  palette.reset(palette.flat.black, palette.flat.white, 2);

  visualizers
    .useInterval("spectrum")
    .create()
    .center().middle()
    .moveUp(oavp.width(0.125))
    .rotate(45, 0, 45)
    .dimensions(oavp.width(0.25), oavp.height(0.25))
    .draw.intervalSpectrumMesh(oavp.width(0.25), 2)
    .done();
}
```

