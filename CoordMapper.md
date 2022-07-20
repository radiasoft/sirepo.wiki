_in progress_

Provides a mapping from "lab" coordinates to vtk's coordinates via a
SIREPO.GEOMETRY.Transform. Also wraps the creation of various Bundles so
the transform gets applied automatically

## Constructor

#### new CoordMapper(transform)

##### Parameters:

| Name        | Type                                                      | Description                                                           |
|-------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| `transform` | SIREPO.GEOMETRY.Transform | a Transform to translate between "lab" and "local" coordinate systems |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    590](sirepo-plotting-vtk.js.html#line590)



### Methods

#### buildActorBundle(source, transform, actorProperties)



Creates a Bundle from an arbitrary source



##### Parameters:

| Name              | Type                                                      | Description                                                           |
|-------------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| `source`          | \*                        | a vtk source, reader, etc.                                            |
| `transform`       | SIREPO.GEOMETRY.Transform | a Transform to translate between "lab" and "local" coordinate systems |
| `actorProperties` | Object                    | a map of actor properties (e.g. 'color') to values                    |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    604](sirepo-plotting-vtk.js.html#line604)

#### buildBox(labSize, labCenter, actorProperties) → {[BoxBundle](BoxBundle.html)}



Builds a box



##### Parameters:

| Name              | Type                                             | Description                                                |
|-------------------|--------------------------------------------------|------------------------------------------------------------|
| `labSize`         | Array.\<number\> | array of the x, y, z sides of the box in the lab           |
| `labCenter`       | Array.\<number\> | array of the x, y, z coords of the box's center in the lab |
| `actorProperties` | Object           | a map of actor properties (e.g. 'color') to values         |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    615](sirepo-plotting-vtk.js.html#line615)

##### Returns:

Type  
[BoxBundle](BoxBundle.html)

#### buildLine(labP1, labP2, actorProperties) → {[LineBundle](LineBundle.html)}



Builds a line



##### Parameters:

| Name              | Type                                             | Description                                        |
|-------------------|--------------------------------------------------|----------------------------------------------------|
| `labP1`           | Array.\<number\> | 1st point                                          |
| `labP2`           | Array.\<number\> | 2nd point                                          |
| `actorProperties` | Object           | a map of actor properties (e.g. 'color') to values |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    626](sirepo-plotting-vtk.js.html#line626)

##### Returns:

Type  
[LineBundle](LineBundle.html)

#### buildPlane(labOrigin, labP1, labP2, actorProperties) → {[LineBundle](LineBundle.html)}



Builds a plane



##### Parameters:

| Name              | Type                                             | Description                                        |
|-------------------|--------------------------------------------------|----------------------------------------------------|
| `labOrigin`       | Array.\<number\> | origin                                             |
| `labP1`           | Array.\<number\> | 1st point                                          |
| `labP2`           | Array.\<number\> | 2nd point                                          |
| `actorProperties` | Object           | a map of actor properties (e.g. 'color') to values |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    638](sirepo-plotting-vtk.js.html#line638)

##### Returns:

Type  
[LineBundle](LineBundle.html)

#### buildSphere(labCenter, radius, actorProperties) → {[SphereBundle](SphereBundle.html)}



Builds a sphere



##### Parameters:

| Name              | Type                                             | Description                                        |
|-------------------|--------------------------------------------------|----------------------------------------------------|
| `labCenter`       | Array.\<number\> | center in the lab                                  |
| `radius`          | number           |                                                    |
| `actorProperties` | Object           | a map of actor properties (e.g. 'color') to values |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    649](sirepo-plotting-vtk.js.html#line649)

##### Returns:

Type  
[SphereBundle](SphereBundle.html)
