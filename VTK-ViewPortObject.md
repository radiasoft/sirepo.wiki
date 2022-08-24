## ViewPortObject(source, renderer)

A 2-dimensional representation of a 3-dimensional vtk object


## Constructor

#### new ViewPortObject(source, renderer)

##### Parameters:

| Name       | Type                                                           | Description                |
|------------|----------------------------------------------------------------|----------------------------|
| `source`   | \*                             | a vtk source, reader, etc. |
| `renderer` | vtk.Rendering.Core.vtkRenderer | a vtk renderer             |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    657](sirepo-plotting-vtk.js.html#line657)



### Members

#### source :\*



vtk source



##### Type:

-   \*

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    664](sirepo-plotting-vtk.js.html#line664)

#### worldCoord :vtk.Rendering.Core.vtkCoordinate



vtk coordinate system



##### Type:

-   vtk.Rendering.Core.vtkCoordinate

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    667](sirepo-plotting-vtk.js.html#line667)

### Methods

#### boundingRect() → {Rect}



Calculates the rectangle surrounding the vtk object, projected into the
viewport



Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    677](sirepo-plotting-vtk.js.html#line677)

##### Returns:

Type  
Rect

#### externalViewportEdgesForDimension(dim) → {Array.\<LineSegment\>}



An external edge has all other corners on the same side of the line it
defines



##### Parameters:

| Name  | Type                                   | Description         |
|-------|----------------------------------------|---------------------|
| `dim` | string | dimension (x\|y\|z) |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    698](sirepo-plotting-vtk.js.html#line698)

##### Returns:

Type  
Array.\<LineSegment\>

#### extrema() → {Object}



points on the screen that have the largest and smallest values in each
dimension



Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    727](sirepo-plotting-vtk.js.html#line727)

##### Returns:


\- mapping of dimension to the extrema, e.g. {x: \[p1, p2, ...\], ...}



Type  
Object

#### viewPortCorners() → {Array.\<Point\>}



Translates corners from vtk world to viewport



Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    766](sirepo-plotting-vtk.js.html#line766)

##### Returns:

Type  
Array.\<Point\>

#### viewportEdges() → {Object}



Translates edges from vtk world to viewport



Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    774](sirepo-plotting-vtk.js.html#line774)

##### Returns:



\- mapping of dimension to the edges, e.g. {x: \[LineSegment1,
LineSegment2\], ...}



Type  
Object

#### viewPortPoint(worldPoint) → {Point}



Translates a 3-dimensional Point in the vttk world corresponding to the
given 2-dimensional point in the viewport



##### Parameters:

| Name         | Type                                  | Description |
|--------------|---------------------------------------|-------------|
| `worldPoint` | Point |             |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    743](sirepo-plotting-vtk.js.html#line743)

##### Returns:

Type  
Point

#### viewPortPoints(coords) → {Array.\<Point\>}



Translates the given Points from vtk world to viewport



##### Parameters:

| Name     | Type                                            | Description |
|----------|-------------------------------------------------|-------------|
| `coords` | Array.\<Point\> | 3d points   |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    758](sirepo-plotting-vtk.js.html#line758)

##### Returns:



\- 2d points



Type  
Array.\<Point\>

#### worldCenter() → {Point}



Gets the center of the vtk object



Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    792](sirepo-plotting-vtk.js.html#line792)

##### Returns:

Type  
Point

#### worldCorners() → {Array.\<Point\>}



Gets the corners of the vtk object. Subclasses should override



Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    800](sirepo-plotting-vtk.js.html#line800)

##### Returns:

Type  
Array.\<Point\>

#### worldEdges() → {Object}



Gets the edges - that is, the lines connecting corners. Subclasses
should override



Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    808](sirepo-plotting-vtk.js.html#line808)

##### Returns:

Type  
Object


