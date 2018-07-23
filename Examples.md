#### Interval Spectrum Mesh with zSquares

```java
void setupExamples() {
  entities.addInterval("spectrum", 30, analysis.getAvgSize());
}

void updateExamples() {
  entities.getInterval("spectrum").update(analysis.getSpectrum());
}

void drawExamples() {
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
void setupExamples() {
  entities.addPulser("example");
  entities.addEmissions("example");
  entities.addInterval("example", 10, 1);
}

void updateExamples() {
  entities.getPulser("example").pulseIf(analysis.isBeatOnset());
  emitters.useEmissions("example").emitIf(analysis.isBeatOnset());
  entities.getInterval("example").update(entities.getPulser("example").getValue());
}

void drawExamples() {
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