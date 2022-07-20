_subject to change - please see the latest code_

### VTKUtils
Collection of static methods

## Constructor

#### new VTKUtils()

Source:
- [sirepo-plotting-vtk line 12](https://github.com/radiasoft/sirepo/blob/1295c8dfbb758e5a4b41a05f21582c12aebe0085/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L12) 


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

