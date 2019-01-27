#### Contents
* <a href="#center">center</a>
* <a href="#middle">middle</a>
* <a href="#left">left</a>
* <a href="#right">right</a>
* <a href="#top">top</a>
* <a href="#bottom">bottom</a>
* <a href="#rotate">rotate</a>
* <a href="#rotate-clockwise">rotateClockwise</a>
* <a href="#next">next</a>
* <a href="#move">move</a>
* <a href="#move-up">moveUp</a>
* <a href="#move-down">moveDown</a>
* <a href="#move-left">moveLeft</a>
* <a href="#move-right">moveRight</a>
* <a href="#move-backward">moveBackward</a>
* <a href="#move-forward">moveForward</a>
* <a href="#create">create</a>
* <a href="#start-style">startStyle</a>
* <a href="#end-style">endStyle</a>
* <a href="#no-fill-style">noFillStyle</a>
* <a href="#no-stroke-style">noStrokeStyle</a>
* <a href="#fill-color">fillColor</a>
* <a href="#stroke-color">strokeColor</a>
* <a href="#stroke-weight-style">strokeWeightStyle</a>
* <a href="#image-tint">imageTint</a>
* <a href="#done">done</a>
* <a href="#use-pulser">usePulser</a>
* <a href="#use-interval">useInterval</a>
* <a href="#use-grid-interval">useGridInterval</a>
* <a href="#use-emissions">useEmissions</a>
* <a href="#use-rhythm">useRhythm</a>
* <a href="#use-terrain">useTerrain</a>
* <a href="#dimensions">dimensions</a>
* <a href="#draw.basic-square">draw.basicSquare</a>
* <a href="#draw.basic-diamond">draw.basicDiamond</a>
* <a href="#draw.basic-circle">draw.basicCircle</a>
* <a href="#draw.basic-z-square">draw.basicZSquare</a>
* <a href="#draw.interval-spectrum-mesh">draw.intervalSpectrumMesh</a>
* <a href="#draw.basic-spectrum-bars">draw.basicSpectrumBars</a>
* <a href="#draw.basic-spectrum-wire">draw.basicSpectrumWire</a>
* <a href="#draw.basic-spectrum-radial-bars">draw.basicSpectrumRadialBars</a>
* <a href="#draw.basic-spectrum-radial-wire">draw.basicSpectrumRadialWire</a>
* <a href="#draw.basic-waveform-wire">draw.basicWaveformWire</a>
* <a href="#draw.basic-waveform-radial-wire">draw.basicWaveformRadialWire</a>
* <a href="#draw.basic-level-flatbox">draw.basicLevelFlatbox</a>
* <a href="#draw.basic-level-bars">draw.basicLevelBars</a>
* <a href="#draw.interval-level-bars">draw.intervalLevelBars</a>
* <a href="#draw.basic-level-cube">draw.basicLevelCube</a>
* <a href="#draw.pulser-flatbox">draw.pulserFlatbox</a>
* <a href="#draw.grid-interval-level-square">draw.gridIntervalLevelSquare</a>
* <a href="#draw.grid-interval-diamond">draw.gridIntervalDiamond</a>
* <a href="#draw.pulser-circle">draw.pulserCircle</a>
* <a href="#draw.pulser-square">draw.pulserSquare</a>
* <a href="#draw.interval-ghost-circle">draw.intervalGhostCircle</a>
* <a href="#draw.interval-ghost-square">draw.intervalGhostSquare</a>
* <a href="#draw.grid-interval-flatbox">draw.gridIntervalFlatbox</a>
* <a href="#draw.grid-interval-square">draw.gridIntervalSquare</a>
* <a href="#draw.emission-spectrum-wire">draw.emissionSpectrumWire</a>
* <a href="#draw.emission-square">draw.emissionSquare</a>
* <a href="#draw.emission-color-square">draw.emissionColorSquare</a>
* <a href="#draw.emission-color-diamond">draw.emissionColorDiamond</a>
* <a href="#draw.emission-circle">draw.emissionCircle</a>
* <a href="#draw.emission-connected-rings">draw.emissionConnectedRings</a>
* <a href="#draw.emission-color-connected-rings">draw.emissionColorConnectedRings</a>
* <a href="#draw.emission-splash-square">draw.emissionSplashSquare</a>
* <a href="#draw.emission-splash-circle">draw.emissionSplashCircle</a>
* <a href="#draw.emission-chevron">draw.emissionChevron</a>
* <a href="#draw.emission-color-chevron">draw.emissionColorChevron</a>
* <a href="#draw.terrain-hills">draw.terrainHills</a>
* <a href="#draw.centered-svg">draw.centeredSvg</a>
* <a href="#draw.img">draw.img</a>
* <a href="#draw.movie">draw.movie</a>

---

<a name="center"/>

| | <h2>center</h2> |
| :--- | :--- |
| Description | Center the drawing origin horizontally |
| Syntax | `center()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="middle"/>

| | <h2>middle</h2> |
| :--- | :--- |
| Description | Center the drawing origin vertically |
| Syntax | `middle()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="left"/>

| | <h2>left</h2> |
| :--- | :--- |
| Description | Set horizontal drawing origin to left of screen |
| Syntax | `left()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="right"/>

| | <h2>right</h2> |
| :--- | :--- |
| Description | Set horizontal drawing origin to right of screen |
| Syntax | `right()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="top"/>

| | <h2>top</h2> |
| :--- | :--- |
| Description | Set vertical drawing origin to top of screen |
| Syntax | `top()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="bottom"/>

| | <h2>bottom</h2> |
| :--- | :--- |
| Description | Set vertical drawing origin to bottom of screen |
| Syntax | `bottom()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="rotate"/>

| | <h2>rotate</h2> |
| :--- | :--- |
| Description | Rotate around relative position to origin |
| Syntax | `rotate(float x)`<br>`rotate(float x, float y)`<br>`rotate(float x, float y, float z)`<br> |
| Parameters | **x** - float: the x angle<br>**y** - float: the y angle<br>**z** - float: the z angle<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="rotate-clockwise"/>

| | <h2>rotateClockwise</h2> |
| :--- | :--- |
| Description | Rotate around relative position to origin |
| Syntax | `rotateClockwise(float x)`<br> |
| Parameters | **x** - float: the x angle<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="next"/>

| | <h2>next</h2> |
| :--- | :--- |
| Description | Instantiates the next visualization |
| Syntax | `next()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="move"/>

| | <h2>move</h2> |
| :--- | :--- |
| Description | Translate the drawing origin for the visualizer |
| Syntax | `move(float x, float y)`<br>`move(float x, float y, float z)`<br> |
| Parameters | **x** - float: the x translation<br>**y** - float: the y translation<br>**z** - float: the z translation<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="move-up"/>

| | <h2>moveUp</h2> |
| :--- | :--- |
| Description | Translate the drawing origin upwards |
| Syntax | `moveUp(float distance)`<br> |
| Parameters | **distance** - float: the displacement<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="move-down"/>

| | <h2>moveDown</h2> |
| :--- | :--- |
| Description | Translate the drawing origin downwards |
| Syntax | `moveDown(float distance)`<br> |
| Parameters | **distance** - float: the displacement<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="move-left"/>

| | <h2>moveLeft</h2> |
| :--- | :--- |
| Description | Translate the drawing origin to the left |
| Syntax | `moveLeft(float distance)`<br> |
| Parameters | **distance** - float: the displacement<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="move-right"/>

| | <h2>moveRight</h2> |
| :--- | :--- |
| Description | Translate the drawing origin to the right |
| Syntax | `moveRight(float distance)`<br> |
| Parameters | **distance** - float: the displacement<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="move-backward"/>

| | <h2>moveBackward</h2> |
| :--- | :--- |
| Description | Translate the drawing origin backwards |
| Syntax | `moveBackward(float distance)`<br> |
| Parameters | **distance** - float: the displacement<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="move-forward"/>

| | <h2>moveForward</h2> |
| :--- | :--- |
| Description | Translate the drawing origin forwards |
| Syntax | `moveForward(float distance)`<br> |
| Parameters | **distance** - float: the displacement<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="create"/>

| | <h2>create</h2> |
| :--- | :--- |
| Description | Instantiate a new visualization |
| Syntax | `create()`<br>`create(float x, float y)`<br>`create(float x, float y, float rotationX, float rotationY)`<br>`create(float x, float y, float z)`<br>`create(float x, float y, float z, float rotationX, float rotationY, float rotationZ)`<br> |
| Parameters | **x** - float: the x translation<br>**y** - float: the y translation<br>**z** - float: the z translation<br>**rotationX** - float: the X rotation<br>**rotationY** - float: the Y rotation<br>**rotationZ** - float: the Z rotation<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="start-style"/>

| | <h2>startStyle</h2> |
| :--- | :--- |
| Description | Instantiate a new drawing style |
| Syntax | `startStyle()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="end-style"/>

| | <h2>endStyle</h2> |
| :--- | :--- |
| Description | Conclude a drawing style |
| Syntax | `endStyle()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="no-fill-style"/>

| | <h2>noFillStyle</h2> |
| :--- | :--- |
| Description | Set no fill styling |
| Syntax | `noFillStyle()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="no-stroke-style"/>

| | <h2>noStrokeStyle</h2> |
| :--- | :--- |
| Description | Set no stroke styling |
| Syntax | `noStrokeStyle()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="fill-color"/>

| | <h2>fillColor</h2> |
| :--- | :--- |
| Description | Set fill color |
| Syntax | `fillColor(color customColor)`<br>`fillColor(color customColor, float opacity)`<br> |
| Parameters | **customColor** - color: the color<br>**opacity** - float: the opacity value<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="stroke-color"/>

| | <h2>strokeColor</h2> |
| :--- | :--- |
| Description | Set stroke color |
| Syntax | `strokeColor(color customColor)`<br>`strokeColor(color customColor, float opacity)`<br> |
| Parameters | **customColor** - color: the color<br>**opacity** - float: the opacity value<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="stroke-weight-style"/>

| | <h2>strokeWeightStyle</h2> |
| :--- | :--- |
| Description | Set stroke weight style |
| Syntax | `strokeWeightStyle(float weight)`<br> |
| Parameters | **weight** - float: the stroke weight value<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="image-tint"/>

| | <h2>imageTint</h2> |
| :--- | :--- |
| Description | Set image tint |
| Syntax | `imageTint(float a, float b)`<br>`imageTint(float a, float b, float c)`<br>`imageTint(float a, float b, float c, float d)`<br>`imageTint(color customColor, float alpha)`<br> |
| Parameters | **customColor** - color: the color value<br>**alpha** - float: the alpha value<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="done"/>

| | <h2>done</h2> |
| :--- | :--- |
| Description | Conclude a visualization draw routine |
| Syntax | `done()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="use-pulser"/>

| | <h2>usePulser</h2> |
| :--- | :--- |
| Description | Select a Pulser entity to use |
| Syntax | `usePulser(String name)`<br> |
| Parameters | **name** - String: the name of the Pulser entity<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="use-interval"/>

| | <h2>useInterval</h2> |
| :--- | :--- |
| Description | Select an Interval entity to use |
| Syntax | `useInterval(String name)`<br> |
| Parameters | **name** - String: the name of the interval entity<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="use-grid-interval"/>

| | <h2>useGridInterval</h2> |
| :--- | :--- |
| Description | Select a GridInterval entity to use |
| Syntax | `useGridInterval(String name)`<br> |
| Parameters | **name** - String: the name of the GridInterval entity<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="use-emissions"/>

| | <h2>useEmissions</h2> |
| :--- | :--- |
| Description | Select an Emissions entity to use |
| Syntax | `useEmissions(String name)`<br> |
| Parameters | **name** - String: the name of the Emissions entity<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="use-rhythm"/>

| | <h2>useRhythm</h2> |
| :--- | :--- |
| Description | Select a Rhythm entity to use |
| Syntax | `useRhythm(String name)`<br> |
| Parameters | **name** - String: the name of the Rhythm entity<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="use-terrain"/>

| | <h2>useTerrain</h2> |
| :--- | :--- |
| Description | Select a Terrain entity to use |
| Syntax | `useTerrain(String name)`<br> |
| Parameters | **name** - String: the name of the Terrain entity<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="dimensions"/>

| | <h2>dimensions</h2> |
| :--- | :--- |
| Description | Set the current width and height of the visualization |
| Syntax | `dimensions(float w, float h)`<br> |
| Parameters | **w** - float: the width<br>**h** - float: the height<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-square"/>

| | <h2>draw.basicSquare</h2> |
| :--- | :--- |
| Description | Draw a basic square |
| Syntax | `draw.basicSquare(float size)`<br>`draw.basicSquare(float size, int mode)`<br> |
| Parameters | **size** - float: the length and width of the square<br>**mode** - int: the rectangle mode<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-diamond"/>

| | <h2>draw.basicDiamond</h2> |
| :--- | :--- |
| Description | Draw a basic diamond |
| Syntax | `draw.basicDiamond(float size)`<br> |
| Parameters | **size** - float: the length and width of the diamond<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-circle"/>

| | <h2>draw.basicCircle</h2> |
| :--- | :--- |
| Description | Draw a basic circle |
| Syntax | `draw.basicCircle(float radius)`<br> |
| Parameters | **radius** - float: the radius of the circle<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-z-square"/>

| | <h2>draw.basicZSquare</h2> |
| :--- | :--- |
| Description | Draw a basic square with displacement in the Z dimension |
| Syntax | `draw.basicZSquare(float size, float distance)`<br> |
| Parameters | **size** - float: the length and width of the square<br>**distance** - float: the distance in the Z dimension<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.interval-spectrum-mesh"/>

| | <h2>draw.intervalSpectrumMesh</h2> |
| :--- | :--- |
| Description | Draw a mesh generated with an interval of incoming spectrum values |
| Syntax | `draw.intervalSpectrumMesh(float scale, int specSample)`<br> |
| Parameters | **scale** - float: the scale of the mesh<br>**specSample** - int: the sample size to use from incoming spectrum values<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-spectrum-bars"/>

| | <h2>draw.basicSpectrumBars</h2> |
| :--- | :--- |
| Description | Draw a spectrum visualizer with bars |
| Syntax | `draw.basicSpectrumBars()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-spectrum-wire"/>

| | <h2>draw.basicSpectrumWire</h2> |
| :--- | :--- |
| Description | Draw a spectrum visualizer as a wire |
| Syntax | `draw.basicSpectrumWire()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-spectrum-radial-bars"/>

| | <h2>draw.basicSpectrumRadialBars</h2> |
| :--- | :--- |
| Description | Draw a radial spectrum visualizer as bars |
| Syntax | `draw.basicSpectrumRadialBars(float scale, float rangeStart, float rangeEnd, float rotation)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br>**rangeStart** - float: the starting radius<br>**rangeEnd** - float: the ending radius<br>**rotation** - float: the degree rotation<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-spectrum-radial-wire"/>

| | <h2>draw.basicSpectrumRadialWire</h2> |
| :--- | :--- |
| Description | Draw a radial spectrum visualizer as a wire |
| Syntax | `draw.basicSpectrumRadialWire(float rangeStart, float rangeEnd, float rotation)`<br> |
| Parameters | **rangeStart** - float: the starting radius<br>**rangeEnd** - float: the ending radius<br>**rotation** - float: the degree rotation<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-waveform-wire"/>

| | <h2>draw.basicWaveformWire</h2> |
| :--- | :--- |
| Description | Draw a basic waveform as a wire |
| Syntax | `draw.basicWaveformWire()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-waveform-radial-wire"/>

| | <h2>draw.basicWaveformRadialWire</h2> |
| :--- | :--- |
| Description | Draw a radial waveform visualizer as a wire |
| Syntax | `draw.basicWaveformRadialWire(float scale, float rangeStart, float rangeEnd, float rotation)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br>**rangeStart** - float: the starting radius<br>**rangeEnd** - float: the ending radius<br>**rotation** - float: the degree rotation<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-level-flatbox"/>

| | <h2>draw.basicLevelFlatbox</h2> |
| :--- | :--- |
| Description | Draw a basic level flatbox |
| Syntax | `draw.basicLevelFlatbox(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-level-bars"/>

| | <h2>draw.basicLevelBars</h2> |
| :--- | :--- |
| Description | Draw a basic level bars |
| Syntax | `draw.basicLevelBars()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.interval-level-bars"/>

| | <h2>draw.intervalLevelBars</h2> |
| :--- | :--- |
| Description | Draw interval level bars |
| Syntax | `draw.intervalLevelBars(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.basic-level-cube"/>

| | <h2>draw.basicLevelCube</h2> |
| :--- | :--- |
| Description | Draw a basic level cube |
| Syntax | `draw.basicLevelCube(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.pulser-flatbox"/>

| | <h2>draw.pulserFlatbox</h2> |
| :--- | :--- |
| Description | Draw a pulsing flatbox |
| Syntax | `draw.pulserFlatbox(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.grid-interval-level-square"/>

| | <h2>draw.gridIntervalLevelSquare</h2> |
| :--- | :--- |
| Description | Draw a grid interval level square |
| Syntax | `draw.gridIntervalLevelSquare()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.grid-interval-diamond"/>

| | <h2>draw.gridIntervalDiamond</h2> |
| :--- | :--- |
| Description | Draw a grid interval diamond |
| Syntax | `draw.gridIntervalDiamond()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.pulser-circle"/>

| | <h2>draw.pulserCircle</h2> |
| :--- | :--- |
| Description | Draw a pulser circle |
| Syntax | `draw.pulserCircle(float minRadius, float maxRadius)`<br> |
| Parameters | **minRadius** - float: the minimum radius of the circle<br>**maxRadius** - float: the maximum radius of the circle<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.pulser-square"/>

| | <h2>draw.pulserSquare</h2> |
| :--- | :--- |
| Description | Draw a pulser square |
| Syntax | `draw.pulserSquare(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.interval-ghost-circle"/>

| | <h2>draw.intervalGhostCircle</h2> |
| :--- | :--- |
| Description | Draw an interval based ghost circle |
| Syntax | `draw.intervalGhostCircle(float minRadius, float maxRadius, int trailSize)`<br> |
| Parameters | **minRadius** - float: the minimum radius of the circle<br>**maxRadius** - float: the maximum radius of the circle<br>**trailSize** - int: the number of trailing circles<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.interval-ghost-square"/>

| | <h2>draw.intervalGhostSquare</h2> |
| :--- | :--- |
| Description | Draw an interval based ghost square |
| Syntax | `draw.intervalGhostSquare(float minSize, float maxSize, int trailSize)`<br> |
| Parameters | **minSize** - float: the minimum size of the square<br>**maxSize** - float: the maximum size of the square<br>**trailSize** - int: the number of trailing squares<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.grid-interval-flatbox"/>

| | <h2>draw.gridIntervalFlatbox</h2> |
| :--- | :--- |
| Description | Draw a grid interval based grid flatbox |
| Syntax | `draw.gridIntervalFlatbox(float scale)`<br> |
| Parameters | **scale** - float: the scale (height) of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.grid-interval-square"/>

| | <h2>draw.gridIntervalSquare</h2> |
| :--- | :--- |
| Description | Draw a grid interval based square |
| Syntax | `draw.gridIntervalSquare()`<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-spectrum-wire"/>

| | <h2>draw.emissionSpectrumWire</h2> |
| :--- | :--- |
| Description | Draw an emission based spectrum wire |
| Syntax | `draw.emissionSpectrumWire(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-square"/>

| | <h2>draw.emissionSquare</h2> |
| :--- | :--- |
| Description | Draw an emission based square |
| Syntax | `draw.emissionSquare(float size, float scale)`<br> |
| Parameters | **size** - float: the size of the shape<br>**scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-color-square"/>

| | <h2>draw.emissionColorSquare</h2> |
| :--- | :--- |
| Description | Draw an emission based square |
| Syntax | `draw.emissionColorSquare(float size, float scale)`<br> |
| Parameters | **size** - float: the size of the shape<br>**scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-color-diamond"/>

| | <h2>draw.emissionColorDiamond</h2> |
| :--- | :--- |
| Description | Draw an emission based diamond |
| Syntax | `draw.emissionColorDiamond(float size, float scale)`<br> |
| Parameters | **size** - float: the size of the shape<br>**scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-circle"/>

| | <h2>draw.emissionCircle</h2> |
| :--- | :--- |
| Description | Draw an emission based circle |
| Syntax | `draw.emissionCircle(float radius, float scale)`<br> |
| Parameters | **radius** - float: the radius of the circle<br>**scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-connected-rings"/>

| | <h2>draw.emissionConnectedRings</h2> |
| :--- | :--- |
| Description | Draw emission based connected rings |
| Syntax | `draw.emissionConnectedRings(float radius, float scale)`<br> |
| Parameters | **radius** - float: the radius of the rings<br>**scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-color-connected-rings"/>

| | <h2>draw.emissionColorConnectedRings</h2> |
| :--- | :--- |
| Description | Draw emission based colored connected rings |
| Syntax | `draw.emissionColorConnectedRings(float radius, float scale)`<br> |
| Parameters | **radius** - float: the radius of the rings<br>**scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-splash-square"/>

| | <h2>draw.emissionSplashSquare</h2> |
| :--- | :--- |
| Description | Draw an emission based splash square |
| Syntax | `draw.emissionSplashSquare(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-splash-circle"/>

| | <h2>draw.emissionSplashCircle</h2> |
| :--- | :--- |
| Description | Draw an emission based splash circle |
| Syntax | `draw.emissionSplashCircle(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-chevron"/>

| | <h2>draw.emissionChevron</h2> |
| :--- | :--- |
| Description | Draw an emission based chevron |
| Syntax | `draw.emissionChevron(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.emission-color-chevron"/>

| | <h2>draw.emissionColorChevron</h2> |
| :--- | :--- |
| Description | Draw an emission based colored chevron |
| Syntax | `draw.emissionColorChevron(float scale)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.terrain-hills"/>

| | <h2>draw.terrainHills</h2> |
| :--- | :--- |
| Description | Draw terrain hills |
| Syntax | `draw.terrainHills(float scale, float displacement, int windowSize, int phaseShift, float position)`<br> |
| Parameters | **scale** - float: the scale of the visualizer<br>**displacement** - float: the displacement from starting terrain data<br>**windowSize** - int: the window of the terrain data<br>**phaseShift** - int: the phase shift through terrain data<br>**position** - float: the position in terrain data<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.centered-svg"/>

| | <h2>draw.centeredSvg</h2> |
| :--- | :--- |
| Description | Draw a centered svg |
| Syntax | `draw.centeredSvg(String svgName, float scaleFactor)`<br> |
| Parameters | **svgName** - String: the name of the svg file<br>**scaleFactor** - float: the scale factor of the svg<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.img"/>

| | <h2>draw.img</h2> |
| :--- | :--- |
| Description | Draw an image |
| Syntax | `draw.img(String imgName, float scaleFactor)`<br> |
| Parameters | **imgName** - String: the name of the img file<br>**scaleFactor** - float: the scale factor of the image<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |

<a name="draw.movie"/>

| | <h2>draw.movie</h2> |
| :--- | :--- |
| Description | Draw a movie |
| Syntax | `draw.movie(String movieName, float scaleFactor)`<br> |
| Parameters | **movieName** - String: the name of the movie file<br>**scaleFactor** - float: the scale factor of the movie<br> |
| Returns | **[OavpVisualizer](https://github.com/nafeu/oavp/wiki/Visualizer)**<br>Reference to self |
