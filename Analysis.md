#### Contents
* <a href="#toggle-loop">toggleLoop</a>
* <a href="#d-b">dB</a>
* <a href="#detect-beat">detectBeat</a>
* <a href="#get-curr-left-level">getCurrLeftLevel</a>
* <a href="#get-curr-right-level">getCurrRightLevel</a>
* <a href="#get-curr-left-buffer">getCurrLeftBuffer</a>
* <a href="#get-curr-right-buffer">getCurrRightBuffer</a>
* <a href="#forward-mix">forwardMix</a>
* <a href="#forward">forward</a>
* <a href="#get-spectrum">getSpectrum</a>
* <a href="#get-left-buffer">getLeftBuffer</a>
* <a href="#get-right-buffer">getRightBuffer</a>
* <a href="#get-spectrum-val">getSpectrumVal</a>
* <a href="#get-left-buffer">getLeftBuffer</a>
* <a href="#get-right-buffer">getRightBuffer</a>
* <a href="#get-left-level">getLeftLevel</a>
* <a href="#get-right-level">getRightLevel</a>
* <a href="#get-level">getLevel</a>
* <a href="#get-buffer-size">getBufferSize</a>
* <a href="#get-avg-size">getAvgSize</a>
* <a href="#get-max-spectrum-val">getMaxSpectrumVal</a>
* <a href="#get-min-spectrum-val">getMinSpectrumVal</a>
* <a href="#scale-spectrum-val">scaleSpectrumVal</a>
* <a href="#scale-left-level">scaleLeftLevel</a>
* <a href="#scale-right-level">scaleRightLevel</a>
* <a href="#toggle-use-db">toggleUseDB</a>
* <a href="#toggle-first-min-done">toggleFirstMinDone</a>
* <a href="#set-spectrum-smoothing">setSpectrumSmoothing</a>
* <a href="#set-level-smoothing">setLevelSmoothing</a>
* <a href="#set-buffer-smoothing">setBufferSmoothing</a>
* <a href="#is-beat-onset">isBeatOnset</a>

---

<a name="toggle-loop"/>

| | <h2>toggleLoop</h2> |
| :--- | :--- |
| Description | Pause/play any queued audio track |
| Syntax | `toggleLoop()`<br> |
| Returns | void |

<a name="d-b"/>

| | <h2>dB</h2> |
| :--- | :--- |
| Description | Get the logarithmic dB value of x |
| Syntax | `dB(float x)`<br> |
| Parameters | **x** - float: the input value<br> |
| Returns | float<br> |

<a name="detect-beat"/>

| | <h2>detectBeat</h2> |
| :--- | :--- |
| Description | Run beat detection algorithm |
| Syntax | `detectBeat()`<br> |
| Returns | void |

<a name="get-curr-left-level"/>

| | <h2>getCurrLeftLevel</h2> |
| :--- | :--- |
| Description | Get current left channel audio level |
| Syntax | `getCurrLeftLevel()`<br> |
| Returns | float<br>the left level value |

<a name="get-curr-right-level"/>

| | <h2>getCurrRightLevel</h2> |
| :--- | :--- |
| Description | Get current right channel audio level |
| Syntax | `getCurrRightLevel()`<br> |
| Returns | float<br>the right level value |

<a name="get-curr-left-buffer"/>

| | <h2>getCurrLeftBuffer</h2> |
| :--- | :--- |
| Description | Get current ith value in left channel buffer |
| Syntax | `getCurrLeftBuffer(int i)`<br> |
| Parameters | **i** - int: the index<br> |
| Returns | float<br>the current ith value in left channel buffer |

<a name="get-curr-right-buffer"/>

| | <h2>getCurrRightBuffer</h2> |
| :--- | :--- |
| Description | Get current ith value in right channel buffer |
| Syntax | `getCurrRightBuffer(int i)`<br> |
| Parameters | **i** - int: the index<br> |
| Returns | float<br>the current ith value in right channel buffer |

<a name="forward-mix"/>

| | <h2>forwardMix</h2> |
| :--- | :--- |
| Description | Apply fast-fourier transform on currently active mix |
| Syntax | `forwardMix()`<br> |
| Returns | void |

<a name="forward"/>

| | <h2>forward</h2> |
| :--- | :--- |
| Description | Apply fast-fourier transform and spectrum smoothing on audio |
| Syntax | `forward()`<br> |
| Returns | void |

<a name="get-spectrum"/>

| | <h2>getSpectrum</h2> |
| :--- | :--- |
| Description | Get spectrum values |
| Syntax | `getSpectrum()`<br> |
| Returns | float[]<br>array of float values for spectrum |

<a name="get-left-buffer"/>

| | <h2>getLeftBuffer</h2> |
| :--- | :--- |
| Description | Get left channel buffer |
| Syntax | `getLeftBuffer()`<br> |
| Returns | float[]<br>array of float values for left buffer |

<a name="get-right-buffer"/>

| | <h2>getRightBuffer</h2> |
| :--- | :--- |
| Description | Get right channel buffer |
| Syntax | `getRightBuffer()`<br> |
| Returns | float[]<br>array of float values for right buffer |

<a name="get-spectrum-val"/>

| | <h2>getSpectrumVal</h2> |
| :--- | :--- |
| Description | Get ith spectrum value |
| Syntax | `getSpectrumVal(int i)`<br> |
| Parameters | **i** - int: the index<br> |
| Returns | float<br>the ith spectrum value |

<a name="get-left-buffer"/>

| | <h2>getLeftBuffer</h2> |
| :--- | :--- |
| Description | Get ith left buffer value |
| Syntax | `getLeftBuffer(int i)`<br> |
| Parameters | **i** - int: the index<br> |
| Returns | float<br>the ith left buffer value |

<a name="get-right-buffer"/>

| | <h2>getRightBuffer</h2> |
| :--- | :--- |
| Description | Get ith right buffer value |
| Syntax | `getRightBuffer(int i)`<br> |
| Parameters | **i** - int: the index<br> |
| Returns | float<br>the ith right buffer value |

<a name="get-left-level"/>

| | <h2>getLeftLevel</h2> |
| :--- | :--- |
| Description | Get left channel level |
| Syntax | `getLeftLevel()`<br> |
| Returns | float<br>the left channel level |

<a name="get-right-level"/>

| | <h2>getRightLevel</h2> |
| :--- | :--- |
| Description | Get right channel level |
| Syntax | `getRightLevel()`<br> |
| Returns | float<br>the right channel level |

<a name="get-level"/>

| | <h2>getLevel</h2> |
| :--- | :--- |
| Description | Get the scaled average left/right channel level |
| Syntax | `getLevel()`<br> |
| Returns | float<br>the scaled average left/right channel level |

<a name="get-buffer-size"/>

| | <h2>getBufferSize</h2> |
| :--- | :--- |
| Description | Get the current active input buffer size |
| Syntax | `getBufferSize()`<br> |
| Returns | int<br>the current active input buffer size |

<a name="get-avg-size"/>

| | <h2>getAvgSize</h2> |
| :--- | :--- |
| Description | Get the current averaging size |
| Syntax | `getAvgSize()`<br> |
| Returns | int<br>the current averaging size |

<a name="get-max-spectrum-val"/>

| | <h2>getMaxSpectrumVal</h2> |
| :--- | :--- |
| Description | Get the max spectrum value |
| Syntax | `getMaxSpectrumVal()`<br> |
| Returns | float<br>the max spectrum value |

<a name="get-min-spectrum-val"/>

| | <h2>getMinSpectrumVal</h2> |
| :--- | :--- |
| Description | Get the min spectrum value |
| Syntax | `getMinSpectrumVal()`<br> |
| Returns | float<br>the min spectrum value |

<a name="scale-spectrum-val"/>

| | <h2>scaleSpectrumVal</h2> |
| :--- | :--- |
| Description | Get the scaled input spectrum value |
| Syntax | `scaleSpectrumVal(float x)`<br> |
| Parameters | **x** - float: the input spectrum value<br> |
| Returns | float<br>the scaled input spectrum value |

<a name="scale-left-level"/>

| | <h2>scaleLeftLevel</h2> |
| :--- | :--- |
| Description | Get the scaled input left level |
| Syntax | `scaleLeftLevel(float x)`<br> |
| Parameters | **x** - float: the input left level<br> |
| Returns | float<br>the scaled input left level |

<a name="scale-right-level"/>

| | <h2>scaleRightLevel</h2> |
| :--- | :--- |
| Description | Get the scaled input right level |
| Syntax | `scaleRightLevel(float x)`<br> |
| Parameters | **x** - float: the input right level<br> |
| Returns | float<br>the scaled input right level |

<a name="toggle-use-db"/>

| | <h2>toggleUseDB</h2> |
| :--- | :--- |
| Description | Toggle decible usage |
| Syntax | `toggleUseDB()`<br> |
| Returns | void |

<a name="toggle-first-min-done"/>

| | <h2>toggleFirstMinDone</h2> |
| :--- | :--- |
| Description | Toggle first min done |
| Syntax | `toggleFirstMinDone()`<br> |
| Returns | void |

<a name="set-spectrum-smoothing"/>

| | <h2>setSpectrumSmoothing</h2> |
| :--- | :--- |
| Description | Set spectrum smoothing value |
| Syntax | `setSpectrumSmoothing(float newSmoothing)`<br> |
| Parameters | **newSmoothing** - float: the smoothing value<br> |
| Returns | void |

<a name="set-level-smoothing"/>

| | <h2>setLevelSmoothing</h2> |
| :--- | :--- |
| Description | Set level smoothing value |
| Syntax | `setLevelSmoothing(float newSmoothing)`<br> |
| Parameters | **newSmoothing** - float: the smoothing value<br> |
| Returns | void |

<a name="set-buffer-smoothing"/>

| | <h2>setBufferSmoothing</h2> |
| :--- | :--- |
| Description | Set buffer smoothing value |
| Syntax | `setBufferSmoothing(float newSmoothing)`<br> |
| Parameters | **newSmoothing** - float: the smoothing value<br> |
| Returns | void |

<a name="is-beat-onset"/>

| | <h2>isBeatOnset</h2> |
| :--- | :--- |
| Description | Check if current slice is a beat onset |
| Syntax | `isBeatOnset()`<br> |
| Returns | boolean<br> |
