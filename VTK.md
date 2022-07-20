_in progress_

VTK is open-source 3D rendering code authored by [KitWare](https://www.kitware.com/). We use it to visualize particle trajectories in [WarpVND](https://github.com/radiasoft/sirepo/wiki/Warp-VND), magnets in [Radia](https://github.com/radiasoft/sirepo/wiki/Radia), and beamlines in [SRW](https://github.com/radiasoft/sirepo/wiki/Synchrotron-Radiation-Workshop-%28SRW%29) and [OPAL](https://github.com/radiasoft/sirepo/wiki/OPAL). Many upcoming projects also feature 3D visualization.

VTK is available in several languages.  Development is most active in [C++](https://gitlab.kitware.com/vtk/vtk); it can be useful as a guide to its capabilities. We use the [javascript](https://kitware.github.io/vtk-js/api/) version, which though it lags C++, is still under very active development, often releasing several updates in a day. We wait on major versions ("x" of "x.y.z") (or soon thereafter).

We have wrapped common VTK code in our own [classes](https://github.com/radiasoft/sirepo/blob/master/sirepo/package_data/static/js/sirepo-plotting-vtk.js) for ease of reuse across apps; see the documentation below.

## API
- VTKUtils
- VTKScene
- ActorBundle
- CoordMapper
- ViewPortObject


### VTKUtils
Collection of static methods and fields related to vtk

## Constructor

#### new VTKUtils()

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    12](sirepo-plotting-vtk.js.html#line12)


### Methods

#### (static) buildBoundingBox(bounds, padPct) → {[BoxBundle](BoxBundle.html)}
Builds a wireframe box with the specified bounds and optional padding

##### Parameters:

| Name     | Type                                             | Default | Description                                                     |
|----------|--------------------------------------------------|---------|-----------------------------------------------------------------|
| `bounds` | Array.\<number\> |         | the bounds in the format \[xMin, xMax, yMin, yMax, zMin, zMax\] |
| `padPct` | number           | 0       | additional padding as a percentage of the size                  |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    31](sirepo-plotting-vtk.js.html#line31)

##### Returns:

Type  
[BoxBundle](BoxBundle.html)

#### (static) buildOrientationMarke(actor, interactor, location) → {vtk.Interaction.Widgets.vtkOrientationMarkerWidget}

Makes an orientation widget out of the given vtk actor and interactor,
placed in the given corner of the viewport


##### Parameters:

| Name         | Type                                                                                       | Description                      |
|--------------|--------------------------------------------------------------------------------------------|----------------------------------|
| `actor`      | vtk.Rendering.Core.vtkActor                                | vtk actor                        |
| `interactor` | vtk.Rendering.Core.vtkRenderWindowInteractor               | interactor from a render window  |
| `location`   | vtk.Interaction.Widgets.vtkOrientationMarkerWidget.Corners | which corner to place the widget |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    54](sirepo-plotting-vtk.js.html#line54)

##### Returns:

Type  
vtk.Interaction.Widgets.vtkOrientationMarkerWidget

#### (static) colorToFloat(hexStringOrArray) → {Array.\<number\>}


Converts a string or an array of floats to an array of floats using
vtk's conversion util, for use in colors

##### Parameters:

| Name               | Type                                                                                       | Description                                 |
|--------------------|--------------------------------------------------------------------------------------------|---------------------------------------------|
| `hexStringOrArray` | string \| Array.\<number\> | a color string (#rrggbb) or array of floats |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    74](sirepo-plotting-vtk.js.html#line74)

##### Returns:

\- array of floats ranging from 0 - 1.

Type  
Array.\<number\>

#### (static) colorToHex(hexStringOrArray) → {string}


Converts a string or an array of floats to a string using vtk's
conversion util, for use in colors


##### Parameters:

| Name               | Type                                                                                       | Description                                 |
|--------------------|--------------------------------------------------------------------------------------------|---------------------------------------------|
| `hexStringOrArray` | string \| Array.\<number\> | a color string (#rrggbb) or array of floats |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    84](sirepo-plotting-vtk.js.html#line84)

##### Returns:


\- a color string (#rrggbb)


Type  
string

#### (static) interactionMode() → {Object}

Modes when interacting with the vtk canvas

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    18](sirepo-plotting-vtk.js.html#line18)

##### Returns:

\- interactionModes

Type  
Object

#### (static) userMatrix() → {Array.\<Array.\<number\>\>}

Creates a vtk user matrix from a SquareMatrix. \* @param {SquareMatrix}
matrix - vtk actor


Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    93](sirepo-plotting-vtk.js.html#line93)

##### Returns:

Type  
Array.\<Array.\<number\>\>


Documentation generated by [JSDoc
3.6.10](https://github.com/jsdoc/jsdoc) on Wed Jul 13 2022 15:19:06
GMT+0000 (GMT)


### VTKScene
(generated jsdoc)

## ActorBundle
A convenient object bundling a source, actor, and mapper, which almost
always appear together anyway

## Constructor

#### new ActorBundle(source, transform, actorProperties)

##### Parameters:

| Name              | Type                                                      | Description                                                           |
|-------------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| `source`          | \*                        | a vtk source, reader, etc.                                            |
| `transform`       | SIREPO.GEOMETRY.Transform | a Transform to translate between "lab" and "local" coordinate systems |
| `actorProperties` | Object                  | a map of actor properties (e.g. 'color') to values                    |

Source:  
-   [sirepo-plotting-vtk.js](https://github.com/radiasoft/sirepo/blob/8bf6d7c2fdf28c9979075d305d1988c4484a786a/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L322), [line
    322](sirepo-plotting-vtk.js.html#line322)

</div>

### Members

#### <span class="type-signature"></span>actor<span class="type-signature"> :vtk.Rendering.Core.vtkActor</span>

<div class="description">

the transform

</div>

##### Type:

-   <span class="param-type">vtk.Rendering.Core.vtkActor</span>

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    339](sirepo-plotting-vtk.js.html#line339)

#### <span class="type-signature"></span>actorProperties<span class="type-signature"> :vtk.Rendering.Core.Property</span>

<div class="description">

properties of the actor

</div>

##### Type:

-   <span class="param-type">vtk.Rendering.Core.Property</span>

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    344](sirepo-plotting-vtk.js.html#line344)

#### <span class="type-signature"></span>mapper<span class="type-signature"> :vtk.Rendering.Core.vtkMapper</span>

<div class="description">

a mapper

</div>

##### Type:

-   <span class="param-type">vtk.Rendering.Core.vtkMapper</span>

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    333](sirepo-plotting-vtk.js.html#line333)

#### <span class="type-signature"></span>transform<span class="type-signature"> :SIREPO.GEOMETRY.Transform</span>

<div class="description">

the transform

</div>

##### Type:

-   <span class="param-type">SIREPO.GEOMETRY.Transform</span>

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    330](sirepo-plotting-vtk.js.html#line330)

### Methods

#### <span class="type-signature"></span>actorBoundingBox<span class="signature">(padPct)</span><span class="type-signature"> → {[BoxBundle](BoxBundle.html)}</span>

<div class="description">

Builds a wireframe box around this actor, with optional padding

</div>

##### Parameters:

| Name     | Type                                   | Default | Description                                    |
|----------|----------------------------------------|---------|------------------------------------------------|
| `padPct` | <span class="param-type">number</span> | 0       | additional padding as a percentage of the size |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    358](sirepo-plotting-vtk.js.html#line358)

##### Returns:

Type  
<span class="param-type">[BoxBundle](BoxBundle.html)</span>

#### <span class="type-signature"></span>getActorProperty<span class="signature">(name)</span><span class="type-signature"> → {\*}</span>

<div class="description">

Gets the value of the actor property with the given name

</div>

##### Parameters:

| Name   | Type                                   | Description              |
|--------|----------------------------------------|--------------------------|
| `name` | <span class="param-type">string</span> | the name of the property |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    367](sirepo-plotting-vtk.js.html#line367)

##### Returns:

Type  
<span class="param-type">\*</span>

#### <span class="type-signature"></span>setActorProperty<span class="signature">(name, value)</span><span class="type-signature"></span>

<div class="description">

Sets the actor property with the given name to the given value

</div>

##### Parameters:

| Name    | Type                                   | Description              |
|---------|----------------------------------------|--------------------------|
| `name`  | <span class="param-type">string</span> | the name of the property |
| `value` | <span class="param-type">\*</span>     | the value to set         |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    376](sirepo-plotting-vtk.js.html#line376)

#### <span class="type-signature"></span>setColor<span class="signature">(color)</span><span class="type-signature"></span>

<div class="description">

Convenience method for setting the color. Uses colorToFloat to convert

</div>

##### Parameters:

| Name    | Type                                                                                       | Description |
|---------|--------------------------------------------------------------------------------------------|-------------|
| `color` | <span class="param-type">string</span> \| <span class="param-type">Array.\<number\></span> |             |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    389](sirepo-plotting-vtk.js.html#line389)

#### <span class="type-signature"></span>setMapper<span class="signature">(mapper)</span><span class="type-signature"></span>

<div class="description">

Sets the mapper for this bundle as well as the actor

</div>

##### Parameters:

| Name     | Type                                                         | Description |
|----------|--------------------------------------------------------------|-------------|
| `mapper` | <span class="param-type">vtk.Rendering.Core.vtkMapper</span> |             |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    397](sirepo-plotting-vtk.js.html#line397)

#### <span class="type-signature"></span>setSource<span class="signature">(source)</span><span class="type-signature"></span>

<div class="description">

Sets the source for this bundle. Also sets the mapper's input connection
to the source's output

</div>

##### Parameters:

| Name     | Type                               | Description |
|----------|------------------------------------|-------------|
| `source` | <span class="param-type">\*</span> | vtk source  |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    406](sirepo-plotting-vtk.js.html#line406)

Documentation generated by [JSDoc
3.6.10](https://github.com/jsdoc/jsdoc) on Wed Jul 13 2022 15:19:06
GMT+0000 (GMT)

### BoxBundle

A bundle for a cube source


## Constructor

#### new BoxBundle(labSize, labCenter, transform, actorProperties)

##### Parameters:

| Name              | Type                                                      | Description                                                           |
|-------------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| `labSize`         | <span class="param-type">Array.\<number\></span>          | array of the x, y, z sides of the box in the lab                      |
| `labCenter`       | <span class="param-type">Array.\<number\></span>          | array of the x, y, z coords of the box's center in the lab            |
| `transform`       | <span class="param-type">SIREPO.GEOMETRY.Transform</span> | a Transform to translate between "lab" and "local" coordinate systems |
| `actorProperties` | <span class="param-type">Object</span>                    | a map of actor properties (e.g. 'color') to values                    |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    417](sirepo-plotting-vtk.js.html#line417)

</div>

### Methods

#### <span class="type-signature"></span>setCenter<span class="signature">(labCenter)</span><span class="type-signature"></span>

<div class="description">

Sets the center of the box

</div>

##### Parameters:

| Name        | Type                                             | Description                                                |
|-------------|--------------------------------------------------|------------------------------------------------------------|
| `labCenter` | <span class="param-type">Array.\<number\></span> | array of the x, y, z coords of the box's center in the lab |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    443](sirepo-plotting-vtk.js.html#line443)

#### <span class="type-signature"></span>setSize<span class="signature">(labSize-)</span><span class="type-signature"></span>

<div class="description">

Sets the size of the box

</div>

##### Parameters:

| Name       | Type                                             | Description                             |
|------------|--------------------------------------------------|-----------------------------------------|
| `labSize-` | <span class="param-type">Array.\<number\></span> | array of the x, y, z lengths of the box |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    451](sirepo-plotting-vtk.js.html#line451)


Documentation generated by [JSDoc
3.6.10](https://github.com/jsdoc/jsdoc) on Wed Jul 13 2022 15:19:06
GMT+0000 (GMT)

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




