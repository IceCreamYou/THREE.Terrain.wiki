`THREE.Terrain` includes a library, `src/analytics.js`, which provides statistics about a terrain. This library is not bundled into `THREE.Terrain.js` (or `THREE.Terrain.min.js`) so using it requires explicitly including it in your page. The [demo](https://icecreamyou.github.io/THREE.Terrain/) also includes an "Analysis" panel showing statistics for the terrain being viewed. The screenshot below shows the "Analysis" panel on the left:

![Screenshot of the Analysis panel in the THREE.Terrain demo](https://raw.githubusercontent.com/IceCreamYou/THREE.Terrain/gh-pages/demo/img/screenshot1.jpg)

## Running an analysis

You can analyze a terrain like this:

```javascript
var analysis = THREE.Terrain.Analyze(mesh, properties);
```

In this call, `mesh` is the `THREE.Mesh` instance representing the terrain. `properties` is an object holding properties of the terrain. You can (and usually should) pass the same value as `properties` that you pass as the `options` parameter to the `THREE.Terrain()` call when generating a terrain. At a minimum, `properties` must contain the `maxHeight`, `minHeight`, `xSegments`, `ySegments`, `xSize`, and `ySize` attributes.

The resulting `analysis` object contains the properties and methods detailed below.

## Properties of `analysis`

The `analysis` object contains values corresponding to the following sections.

### Elevation and Slope

The `analysis.elevation` object contains summary statistics relating to terrain elevation data. The `analysis.slope` object contains summary statistics relating to terrain slope data. They mostly have the same properties, so they are covered together below.

Note that elevation data is normalized by subtracting the `properties.minHeight` so that the smallest value is at least zero. This was done to make the summary statistics easier to compare by preventing them from being dependent on the vertical location of the whole terrain. You can shift the summary statistics back by adding `elevation.minOffset`, which has the same value as `properties.minHeight`.

"Slope" here refers to the angle (in degrees) between the horizontal plane and a face of the terrain mesh.

- **Sample size (`elevation.sampleSize`, `slope.sampleSize`)**: The number of values in the data set. For elevation, this is the number of vertices in the terrain mesh. For slope, this is the number of faces in the terrain mesh.
- **Min (`elevation.min`, `slope.min`)**: The smallest value in the data set (that is, the elevation of the lowest vertex, or the flattest slope). For elevation, this is typically the same as `properties.minHeight`.
- **Max (`elevation.max`, `slope.max`)**: The largest value in the data set (that is, the elevation of the highest vertex, or the steepest slope). For elevation, this is typically the same as `properties.maxHeight`.
- **Range (`elevation.range`, `slope.range`)**: The difference between the `max` and the `min`.
- **Midrange (`elevation.midrange`, `slope.midrange`)**: The value in the middle of `max` and `min` (i.e. their average) - that is, `(max - min) / 2 + min`.
- **Median (`elevation.median`, `slope.median`)**: The value in the middle of the data set (half the data will be higher than this value, and half will be lower).
- **Interquartile Range / IQR (`elevation.iqr`, `slope.iqr`)**: The difference between the 75th and 25th percentiles of the data. That is, 50% of the data is found within a range of this size.
- **Mean (`elevation.mean`, `slope.mean`)**: The average (arithmetic mean) of the data.
- **Standard deviation / Std dev / Dispersion (`elevation.stdev`, `slope.stdev`)**: A measure of how spread out the data is. Higher values mean the data is more spread out.
- **Coefficient of variation / Relative standard deviation / RSD (`elevation.rsd`, `slope.rsd`)**: A dimensionless measure of dispersion. In other words, RSD is like standard deviation, but not affected by the scale of the data. The formula is `stdev / mean`.
- **Mode (`elevation.modes`, `slope.modes`)**: The most frequently occurring value(s) in the data. This is calculated by dropping the fractional part of each datum, because normally most values in the data sets will be unique.
- **Pearson skew (`elevation.pearsonSkew`, `slope.pearsonSkew`)**: A measure of data symmetry. That is, values farther from zero mean more of the data (e.g. more vertices or more slopes) occur at one end of the range. Technically this is the "moment coefficient of skewness."
- **Groeneveld & Meeden's coefficient / G&M skew (`elevation.groeneveldMeedenSkew`, `slope.groeneveldMeedenSkew`)**: Another measure of data symmetry.
- **Kurtosis (`elevation.kurtosis`, `slope.kurtosis`)**: Describes the shape ("peakedness") of the data. Higher values generally indicate that the data is more concentrated around its center, and lower values indicate that the data is more distributed. Technically this is the "excess kurtosis," meaning it describes how heavy the "tails" of the data distribution are relative to a normal distribution.
- **Offset (`elevation.minOffset`)**: The amount by which the elevation data was shifted in order to normalize it.
- **Fitted standard deviation / Fitted std dev (`slope.stdevFitted`)**: Standard deviation is normally calculated using deviation from the mean of the data set (the slopes in this case). This "fitted" measure instead calculates it using deviation from the slope of the fitted plane (as covered in the "Fitted plane" section below). In practice, this is intended as a measure of the strength of the fit; it describes how close the data is to the fitted plane.
- **Fitted RSD (`slope.rsdFitted`)**: Like fitted standard deviation, but dimensionless - that is, not affected by the scale of the data. This is the fitted standard deviation divided by the fitted plane's slope.

#### Methods

Both the `analysis.elevation` and the `analysis.slope` objects have the following methods:

- **`percentile(p)`**: Calculates the value in the data set at the given percentile `p`. If there is not a value in the data set that is exactly at the given percentage, the returned value is based on a linear interpolation between the nearest values.
- **`percentRank(v)`**: Calculates the percentile of a given value `v` in the data set's range.
- **`drawHistrogram(canvas, bucketCount)`**: Draws a histogram of the data onto `canvas` with `bucketCount` bars.

### Roughness

The `analysis.roughness` object contains summary statistics relating to the roughness of the terrain.

- **2D to 3D area ratio (`roughness.planimetricAreaRatio`)**: The terrain mesh consists of tessellated triangles. This metric is the ratio of the 2D areas of those triangles to the 3D areas of those triangles. The 3D area is larger (unless the triangle is flat) because of its slope. As a result, this is a measurement of how sloped the terrain is; lower values indicate steeper slopes.
- **Terrain Ruggedness Index / TRI (`roughness.terrainRuggednessIndex`)**: A measure of the difference in elevation between points in the terrain and their neighborhoods. Larger values indicate that there is greater deviation, meaning the terrain is more rugged (at any given point, the surroundings are steeper).
- **Jaggedness (`roughness.jaggedness`)**: Measures what percent of vertices in the terrain mesh are either the highest or lowest in their neighborhoods. The lower the value, the smoother the terrain is.

### Fitted plane

The `analysis.fittedPlane` object contains values describing the location and orientation of a plane fitted to the 3D points represented by the terrain mesh's vertices.

- **Slope (`fittedPlane.slope`)**: The slope (in degrees) of the fitted plane.
- **Centroid (`fittedPlane.centroid`)**: A `THREE.Vector3` instance representing the center of the fitted plane in 3D space.
- **Normal (`fittedPlane.normal`)**: A `THREE.Vector3` instance representing the normal vector of the fitted plane.

### Methods

The `analysis` object contains the following methods:

- **`summarize()`**: Returns an object containing textual summaries of certain terrain statistics that are particularly useful in characterizing a terrain. The possible keys are `elevation.stdev`, `elevation.pearsonSkew`, `slope.stdev`, `slope.groeneveldMeedenSkew`, `roughness.jaggedness`, `roughness.terrainRuggednessIndex` (the `.` here is part of the string that is the key, not an indicator of sub-properties). The possible values are one of "very low," "low," "medium," "high," or "very high," based on the value of the relevant statistic compared to typical values.