A 2-dimensional storage class for propogating a single input value through a grid space either linearly, diagonally or dimensionally.

Useful for simulating simples waves across a grid.

#### Options

|Name|Type|Default|Setter|Description|
|-|-|-|-|-|
| delay | int | `1` | `delay(int numFrames)` | Number of render frames to skip before updating |
| averageWeight | float | `1` | `averageWeight(float weight)` | Weight of averages when shifting values through the storage array |

#### Action

On `update(float value)`, propogates values sequentially going left-to-right like so:

```
0 1 2
3 4 5
6 7 8
```

On `updateDimensional(float value)`, propogates values across entire dimension like so:

```
0 1 2
0 1 2
0 1 2
```

On `updateDiagonal(float value)`, propogates values diagonally like so:

```
0 1 2
1 2 3
2 3 4
```

#### setupSketch()

```java
entities.addGridInterval("example", 10, 10);

```

#### updateSketch()

```java
entities.getGridInterval("example").update(analysis.getLevel());

```

#### drawSketch()

```java
OavpGridInterval gridInterval = entities.getGridInterval("example");
for (int i = 0; i < gridInterval.getNumRows(); i++) {
  for (int j = 0; j < gridInterval.getNumCols(); j++) {
    float value = gridInterval.getData(i, j);
    // Do something with 'value'
  }
}
```

#### References
- [Analysis](https://github.com/nafeu/oavp/wiki/Analysis)

---

### More Examples:

#### Level Square

```java
void setupSketch() {
  entities.addGridInterval("example", 10, 10);
}

void updateSketch() {
  entities.getGridInterval("example").update(analysis.getLevel());
}

void drawSketch() {
  palette.reset(palette.flat.black, palette.flat.white, 2);

  visualizers
    .useGridInterval("example")
    .create()
    .left().top()
    .dimensions(oavp.w, oavp.h)
    .draw.gridIntervalSquare()
    .done();
}
```

