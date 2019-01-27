#### Interval Spectrum Mesh with zSquares

```java
void setupSketch() {
  entities.addInterval("spectrum", 30, analysis.getAvgSize());
}

void updateSketch() {
  entities.getInterval("spectrum").update(analysis.getSpectrum());
}

void drawSketch() {
  palette.reset(palette.flat.white, palette.flat.black, 2);

  visualizers
    .useInterval("spectrum")
    .create()
    .center().middle()
    .moveUp(oavp.width(0.125))
    .rotate(45, 0, 45)
    .dimensions(oavp.width(0.25), oavp.height(0.25))
    .draw.intervalSpectrumMesh(oavp.width(0.25), 2)
    .draw.basicZSquare(oavp.width(0.4), oscillate(-100, 100, 0.005))
    .draw.basicZSquare(oavp.width(0.45), oscillate(-100, 100, 0.010))
    .draw.basicZSquare(oavp.width(0.5), oscillate(-100, 100, 0.015))
    .done();
}
```

---

#### Ghost Circle Cube Splash

```java
void setupSketch() {
  entities.addPulser("example");
  entities.addEmissions("example");
  entities.addInterval("example", 10, 1);
}

void updateSketch() {
  entities.getPulser("example").pulseIf(analysis.isBeatOnset());
  emitters.useEmissions("example").emitIf(analysis.isBeatOnset());
  entities.getInterval("example").update(entities.getPulser("example").getValue());
}

void drawSketch() {
  palette.reset(palette.flat.white, palette.flat.blue, 2);

  visualizers
    .useInterval("example")
    .create()
    .center().middle()
    .draw.intervalGhostCircle(0, oavp.width(0.5), 10)
    .done();

  visualizers
    .create()
    .center().middle()
    .rotate(frameCount, frameCount)
    .draw.basicLevelCube(oavp.width(0.75))
    .next()
    .center().middle()
    .rotate(frameCount(-0.25), frameCount(-0.25))
    .draw.basicLevelCube(oavp.width(0.25))
    .done();

  visualizers
    .useEmissions("example")
    .create()
    .center().middle()
    .rotate(0, 0, frameCount(0.25))
    .draw.emissionSplashSquare(oavp.width(0.4))
    .done();
}
```

---

#### Argyle Material Palette Generator

```java
void setupSketch() {
  entities.addPulser("a").duration(1).easing(Ani.QUAD_IN_OUT);
  entities.addGridInterval("a", 5, 5).delay(1);

  palette.add("a", palette.getRandomColor());
  palette.add("b", palette.getRandomColor());
  palette.add("c", palette.getRandomColor());
  palette.add("d", palette.getRandomColor());
  palette.add("bg", palette.getRandomColor());
  println("Palette:");
  println(palette.get("a"));
  println(palette.get("b"));
  println(palette.get("c"));
  println(palette.get("d"));
  println(palette.get("bg"));
}

void updateSketch() {
  entities.getGridInterval("a").updateDimensional(entities.getPulser("a").getValue());
}

void drawSketch() {
  palette.reset(palette.get("bg"), palette.flat.white, 2);

  visualizers
    .create()
    .center().middle()
    .moveRight(10)
    .dimensions(oavp.width(0.4), oavp.height(0.4))
    .useGridInterval("a")
    .startStyle()
    .noStrokeStyle()
      .fillColor(palette.get("a"))
      .draw.gridIntervalDiamond()
    .moveLeft(oavp.width(0.4))
      .fillColor(palette.get("b"))
      .draw.gridIntervalDiamond()
    .rotate(0, 0, -180)
    .moveLeft(oavp.width(0.4))
      .fillColor(palette.get("c"))
      .draw.gridIntervalDiamond()
    .moveLeft(oavp.width(0.4))
      .fillColor(palette.get("d"))
      .draw.gridIntervalDiamond()
    .endStyle()
    .done();

  visualizers
    .create()
    .center().middle()
    .dimensions(oavp.width(0.4), oavp.height(0.4))
    .useGridInterval("a")
    .startStyle()
    .noStrokeStyle()
      .fillColor(palette.get("d"))
      .draw.gridIntervalDiamond()
    .moveLeft(oavp.width(0.4))
      .fillColor(palette.get("a"))
      .draw.gridIntervalDiamond()
    .rotate(0, 0, -180)
    .moveLeft(oavp.width(0.4))
      .fillColor(palette.get("b"))
      .draw.gridIntervalDiamond()
    .moveLeft(oavp.width(0.4))
      .fillColor(palette.get("c"))
      .draw.gridIntervalDiamond()
    .endStyle()
    .done();
}

void keyPressed() {
  if (key == 'q') {
    entities.getPulser("a").pulse();
  }
  if (key == 'w') {
    palette.add("a", palette.getRandomColor());
    palette.add("b", palette.getRandomColor());
    palette.add("c", palette.getRandomColor());
    palette.add("d", palette.getRandomColor());
    palette.add("bg", palette.getRandomColor());
    println("Palette:");
    println(palette.get("a"));
    println(palette.get("b"));
    println(palette.get("c"));
    println(palette.get("d"));
    println(palette.get("bg"));
  }
}
```

---

#### Transitioning Color Osc Squares

```java
void setupSketch() {
  entities.addCamera("default");

  entities.addOscillators("b", "c", "d", "e");

  palette
    .add("a", #B33771)
    .add("b", #3B3B98)
    .add("c", #F8EFBA)
    .add("d", #1B9CFC)
    .add("e", #F97F51);

  entities.addColorRotator("colorA").add(palette);
  entities.addColorRotator("colorB").add(palette).displace(1);
  entities.addColorRotator("colorC").add(palette).displace(2);
  entities.addColorRotator("colorD").add(palette).displace(3);
  entities.addColorRotator("colorE").add(palette).displace(4);
}

void updateSketch() {
  entities.getCamera("default").rotateAroundY(frameCount(0.3), oavp.width(0.4));

  entities.useCamera("default");
}

void drawSketch() {
  palette.reset(entities.getColorRotator("colorA").getColor(), palette.flat.white, 4);

  visualizers
    .create().center().middle().moveBackward(75)
    .startStyle().strokeColor(entities.getColorRotator("colorB").getColor())
    .draw.basicSquare(oavp.width(0.5) * entities.getOscillator("b").getValue())
    .next().center().middle().moveBackward(50).rotate(0, 0, 22.5)
    .startStyle().strokeColor(entities.getColorRotator("colorC").getColor())
    .draw.basicSquare(oavp.width(0.4) * entities.getOscillator("c").getValue())
    .next().center().middle().moveBackward(25).rotate(0, 0, 45)
    .startStyle().strokeColor(entities.getColorRotator("colorD").getColor())
    .draw.basicSquare(oavp.width(0.3) * entities.getOscillator("d").getValue())
    .next().center().middle().rotate(0, 0, 45 + 22.5)
    .startStyle().strokeColor(entities.getColorRotator("colorE").getColor())
    .draw.basicSquare(oavp.width(0.2) * entities.getOscillator("e").getValue())
    .done();
}

void keyPressed() {
  if (key == 'q') {
    entities.getColorRotator("colorA").duration(2).rotate();
    entities.getColorRotator("colorB").duration(2).rotate();
    entities.getColorRotator("colorC").duration(2).rotate();
    entities.getColorRotator("colorD").duration(2).rotate();
    entities.getColorRotator("colorE").duration(2).rotate();
  }
  if (key == 'w') { entities.getOscillator("b").duration(2).easing(Ani.CUBIC_IN_OUT).restart(); }
  if (key == 'e') { entities.getOscillator("c").duration(2).easing(Ani.CUBIC_IN_OUT).restart(); }
  if (key == 'r') { entities.getOscillator("d").duration(2).easing(Ani.CUBIC_IN_OUT).restart(); }
  if (key == 't') { entities.getOscillator("e").duration(2).easing(Ani.CUBIC_IN_OUT).restart(); }
}
```

---

#### XYZ Axis Rotating Flatboxes

```java
void setupSketch() {
  entities.addRotator("anglesX")
    .add(0)
    .add(45)
    .add(90)
    .add(135)
    .add(180);
  entities.addRotator("anglesY")
    .add(0)
    .add(45)
    .add(90)
    .add(135)
    .add(180);
  entities.addRotator("anglesZ")
    .add(0)
    .add(45)
    .add(90)
    .add(135)
    .add(180);
  entities.addColorRotator("colors")
    .add(palette.flat.blue)
    .add(palette.flat.red)
    .add(palette.flat.green)
    .add(palette.flat.yellow);

  entities.getRotator("anglesX").rotate();
  entities.getRotator("anglesY").rotate();
  entities.getRotator("anglesZ").rotate();
  entities.rotateColorRotator("colors");
}

void updateSketch() {

}

void drawSketch() {
  palette.reset(entities.getColorRotator("colors").getColor(), palette.flat.black, 2);

  visualizers
    .create()
    .center().middle()
    .rotate(entities.getRotator("anglesX").getX(), entities.getRotator("anglesY").getX(), entities.getRotator("anglesZ").getX())
    .dimensions(oavp.width(0.25), oavp.height(0.25))
    .draw.basicLevelFlatbox(oscillate(100, 200, 0.005))
    .rotate(entities.getRotator("anglesX").getX(), entities.getRotator("anglesY").getX(), entities.getRotator("anglesZ").getX())
    .moveDown(oavp.width(oscillate(0.125, 0.050, 0.005)))
    .draw.basicLevelFlatbox(oscillate(75, 175, 0.010))
    .rotate(entities.getRotator("anglesX").getX(), entities.getRotator("anglesY").getX(), entities.getRotator("anglesZ").getX())
    .moveDown(oavp.width(oscillate(0.125, 0.050, 0.010)))
    .draw.basicLevelFlatbox(oscillate(50, 150, 0.015))
    .rotate(entities.getRotator("anglesX").getX(), entities.getRotator("anglesY").getX(), entities.getRotator("anglesZ").getX())
    .moveDown(oavp.width(oscillate(0.125, 0.050, 0.015)))
    .draw.basicLevelFlatbox(oscillate(25, 125, 0.020))
    .done();
}

void keyPressed() {
  if (key == 'q') { entities.getRotator("anglesX").rotate(); }
  if (key == 'w') { entities.getRotator("anglesY").rotate(); }
  if (key == 'e') { entities.getRotator("anglesZ").rotate(); }
  if (key == 'r') { entities.rotateColorRotator("colors"); }
}
```

---

#### Emission Spectrum Wire Example

```java
void setupSketch() {
  entities.addEmissions("example");
  emitters.useEmissions("example").duration(2);
}

void updateSketch() {
  emitters.useEmissions("example").emitSpectrum(analysis.isBeatOnset());
}

void drawSketch() {
  palette.reset(palette.flat.white, palette.flat.red, 2);

  visualizers
    .useEmissions("example")
    .dimensions(oavp.width(0.4), oavp.width(0.4))
    .create()
    .center().middle()
    .moveUp(oavp.width(0.4))
    .rotate(45, 0, 45)
    .draw.emissionSpectrumWire(oavp.width(0.4))
    .done();
}

void keyPressed() {
  if (key == 'q') { emitters.useEmissions("example").emitSpectrum(true); }
}
```

---

#### Emission Connected Rings Example

```java
void setupSketch() {
  entities.addEmissions("example");
  emitters.useEmissions("example").duration(2);
}

void updateSketch() {
  emitters.emitAngles(3, 90, analysis.isBeatOnset());
}

void drawSketch() {
  palette.reset(palette.flat.white, palette.flat.blue, 2);

  visualizers
    .useEmissions("example")
    .create()
    .center().middle()
    .draw.emissionConnectedRings(oavp.width(0.25) * analysis.getLevel(), oavp.width(0.25))
    .rotate(0, 0, 180)
    .draw.emissionConnectedRings(oavp.width(0.25) * analysis.getLevel(), oavp.width(0.25))
    .done();
}

void keyPressed() {
  if (key == 'q') { emitters.useEmissions("example").emitAngles(3, 90, true); }
}
```

---

#### Emission Splash Circle Square Chevron

```java
void setupSketch() {
  entities.addEmissions("a");
  entities.addEmissions("b");
  entities.addEmissions("c");
}

void updateSketch() {}

void drawSketch() {
  palette.reset(palette.flat.white, palette.flat.red, 2);

  visualizers
    .create()
    .center().middle()
    .dimensions(oavp.width(0.2), oavp.width(0.1))
    .useEmissions("a")
    .startStyle()
      .strokeColor(palette.flat.blue)
      .draw.emissionSplashSquare(oavp.width(0.4))
    .endStyle()
    .useEmissions("b")
    .startStyle()
      .strokeColor(palette.flat.green)
      .draw.emissionSplashCircle(oavp.width(0.4))
    .endStyle()
    .useEmissions("c")
    .startStyle()
      .strokeColor(palette.flat.red)
      .rotate(0, 0, 90)
      .draw.emissionChevron(oavp.width(0.2))
      .rotate(0, 0, 180)
      .draw.emissionChevron(oavp.width(0.2))
    .endStyle()
    .done();
}

void keyPressed() {
  if (key == 'q') { emitters.useEmissions("a").emit(); }
  if (key == 'w') { emitters.useEmissions("b").emit(); }
  if (key == 'e') { emitters.useEmissions("c").emit(); }
}
```

---

#### Night Terrain

```java
void setupSketch() {
  entities.addTerrain("example");
}

void updateSketch() {

}

void drawSketch() {
  palette.reset(palette.flat.black, palette.flat.darkBlue, 2);

  visualizers
    .useTerrain("example")
    .create()
    .dimensions(oavp.w, oavp.h)
    .top().left()
      .startStyle()
      .fillColor(palette.flat.primary)
      .draw.terrainHills(oavp.height(0.1), oavp.height(0.5), 100, 0, frameCount(0.1))
      .moveForward(2)
      .draw.terrainHills(oavp.height(0.3), oavp.height(0.55), 100, 1000, frameCount(0.3))
      .moveForward(2)
      .draw.terrainHills(oavp.height(0.2), oavp.height(0.7), 100, 2000, frameCount(0.7))
      .endStyle()
    .done();
}
```