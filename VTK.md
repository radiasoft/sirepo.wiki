_in progress_

VTK is open-source 3D rendering code authored by [KitWare](https://www.kitware.com/). We use it to visualize particle trajectories in [WarpVND](https://github.com/radiasoft/sirepo/wiki/Warp-VND), magnets in [Radia](https://github.com/radiasoft/sirepo/wiki/Radia), and beamlines in [SRW](https://github.com/radiasoft/sirepo/wiki/Synchrotron-Radiation-Workshop-%28SRW%29) and [OPAL](https://github.com/radiasoft/sirepo/wiki/OPAL). Many upcoming projects also feature 3D visualization.

VTK is available in several languages.  Development is most active in [C++](https://gitlab.kitware.com/vtk/vtk); it can be useful as a guide to its capabilities. We use the [javascript](https://kitware.github.io/vtk-js/api/) version, which though it lags C++, is still under very active development, often releasing several updates in a day. We wait on major versions ("x" of "x.y.z") (or soon thereafter).

We have wrapped common VTK code in our own [classes](https://github.com/radiasoft/sirepo/blob/master/sirepo/package_data/static/js/sirepo-plotting-vtk.js) for ease of reuse across apps; see the documentation below.

## API
- [[VTKUtils]]
- [[VTKScene]]
- [[Actor Bundles]]
- CoordMapper
- ViewPortObject




### CoordMapper
Provides a mapping from "lab" coordinates to vtk's coordinates via a
SIREPO.GEOMETRY.Transform. Also wraps the creation of various Bundles so
the transform gets applied automatically

## Constructor

#### new CoordMapper(transform)

##### Parameters:

| Name        | Type                                                      | Description                                                           |
|-------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| `transform` | <span class="param-type">SIREPO.GEOMETRY.Transform</span> | a Transform to translate between "lab" and "local" coordinate systems |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    590](sirepo-plotting-vtk.js.html#line590)

</div>

### Methods

#### <span class="type-signature"></span>buildActorBundle<span class="signature">(source, transform, actorProperties)</span><span class="type-signature"></span>

<div class="description">

Creates a Bundle from an arbitrary source

</div>

##### Parameters:

| Name              | Type                                                      | Description                                                           |
|-------------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| `source`          | <span class="param-type">\*</span>                        | a vtk source, reader, etc.                                            |
| `transform`       | <span class="param-type">SIREPO.GEOMETRY.Transform</span> | a Transform to translate between "lab" and "local" coordinate systems |
| `actorProperties` | <span class="param-type">Object</span>                    | a map of actor properties (e.g. 'color') to values                    |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    604](sirepo-plotting-vtk.js.html#line604)

#### <span class="type-signature"></span>buildBox<span class="signature">(labSize, labCenter, actorProperties)</span><span class="type-signature"> → {[BoxBundle](BoxBundle.html)}</span>

<div class="description">

Builds a box

</div>

##### Parameters:

| Name              | Type                                             | Description                                                |
|-------------------|--------------------------------------------------|------------------------------------------------------------|
| `labSize`         | <span class="param-type">Array.\<number\></span> | array of the x, y, z sides of the box in the lab           |
| `labCenter`       | <span class="param-type">Array.\<number\></span> | array of the x, y, z coords of the box's center in the lab |
| `actorProperties` | <span class="param-type">Object</span>           | a map of actor properties (e.g. 'color') to values         |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    615](sirepo-plotting-vtk.js.html#line615)

##### Returns:

Type  
<span class="param-type">[BoxBundle](BoxBundle.html)</span>

#### <span class="type-signature"></span>buildLine<span class="signature">(labP1, labP2, actorProperties)</span><span class="type-signature"> → {[LineBundle](LineBundle.html)}</span>

<div class="description">

Builds a line

</div>

##### Parameters:

| Name              | Type                                             | Description                                        |
|-------------------|--------------------------------------------------|----------------------------------------------------|
| `labP1`           | <span class="param-type">Array.\<number\></span> | 1st point                                          |
| `labP2`           | <span class="param-type">Array.\<number\></span> | 2nd point                                          |
| `actorProperties` | <span class="param-type">Object</span>           | a map of actor properties (e.g. 'color') to values |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    626](sirepo-plotting-vtk.js.html#line626)

##### Returns:

Type  
<span class="param-type">[LineBundle](LineBundle.html)</span>

#### <span class="type-signature"></span>buildPlane<span class="signature">(labOrigin, labP1, labP2, actorProperties)</span><span class="type-signature"> → {[LineBundle](LineBundle.html)}</span>

<div class="description">

Builds a plane

</div>

##### Parameters:

| Name              | Type                                             | Description                                        |
|-------------------|--------------------------------------------------|----------------------------------------------------|
| `labOrigin`       | <span class="param-type">Array.\<number\></span> | origin                                             |
| `labP1`           | <span class="param-type">Array.\<number\></span> | 1st point                                          |
| `labP2`           | <span class="param-type">Array.\<number\></span> | 2nd point                                          |
| `actorProperties` | <span class="param-type">Object</span>           | a map of actor properties (e.g. 'color') to values |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    638](sirepo-plotting-vtk.js.html#line638)

##### Returns:

Type  
<span class="param-type">[LineBundle](LineBundle.html)</span>

#### <span class="type-signature"></span>buildSphere<span class="signature">(labCenter, radius, actorProperties)</span><span class="type-signature"> → {[SphereBundle](SphereBundle.html)}</span>

<div class="description">

Builds a sphere

</div>

##### Parameters:

| Name              | Type                                             | Description                                        |
|-------------------|--------------------------------------------------|----------------------------------------------------|
| `labCenter`       | <span class="param-type">Array.\<number\></span> | center in the lab                                  |
| `radius`          | <span class="param-type">number</span>           |                                                    |
| `actorProperties` | <span class="param-type">Object</span>           | a map of actor properties (e.g. 'color') to values |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    649](sirepo-plotting-vtk.js.html#line649)

##### Returns:

Type  
<span class="param-type">[SphereBundle](SphereBundle.html)</span>


Documentation generated by [JSDoc
3.6.10](https://github.com/jsdoc/jsdoc) on Wed Jul 13 2022 15:19:06
GMT+0000 (GMT)


Also see sirepo-geometry.js




