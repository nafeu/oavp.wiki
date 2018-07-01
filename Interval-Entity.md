A multidimensional storage class for storing arrays of floats. The input `float[]` is considered to be a snapshot (ie. the snapshot of audio spectrum values at any moment in time).

In the **draw** loop, this allows you to draw the current snapshot of whatever you are observing, as well as an `n` length history of it's snapshots. Useful for meshes created out of audio spectrum values.

#### Action

On **update**, shifts all the contents of the storage array one position to the right and puts the given snapshot data into first position.

#### setupSketch()

```java
int intervalSize = 100;
int snapshotSize = 1;
entities.addInterval("example", intervalSize, snapshotSize);
```

#### updateSketch()

```java
float averageWeight = 1;
float currentAudioLevel = analysis.getLevel();
entities.getInterval("example").update(currentAudioLevel, averageWeight);
```

#### drawSketch()

```java
OavpInterval interval = entities.getInterval("example");
for (int i = 0; i < interval.getIntervalSize()) {
  float snapshot[] = interval.getIntervalData(i);
  // Do something with 'snapshot[]'
}
```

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

