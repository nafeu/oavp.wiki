A multidimensional storage class for storing arrays of floats. The input float[] is considered to be a snapshot (ie. the snapshot of audio spectrum values at any moment in time).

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

...