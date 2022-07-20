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
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    322](sirepo-plotting-vtk.js.html#line322)


### Members

#### actor :vtk.Rendering.Core.vtkActor

the transform

##### Type:

-   vtk.Rendering.Core.vtkActor

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    339](sirepo-plotting-vtk.js.html#line339)

#### actorProperties :vtk.Rendering.Core.Property

properties of the actor

##### Type:

-   vtk.Rendering.Core.Property

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    344](sirepo-plotting-vtk.js.html#line344)

#### mapper :vtk.Rendering.Core.vtkMapper

a mapper

##### Type:

-   vtk.Rendering.Core.vtkMapper

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    333](sirepo-plotting-vtk.js.html#line333)

#### transform :SIREPO.GEOMETRY.Transform



the transform



##### Type:

-   SIREPO.GEOMETRY.Transform

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    330](sirepo-plotting-vtk.js.html#line330)

### Methods

#### actorBoundingBox(padPct) → {[BoxBundle](BoxBundle.html)}



Builds a wireframe box around this actor, with optional padding



##### Parameters:

| Name     | Type                                   | Default | Description                                    |
|----------|----------------------------------------|---------|------------------------------------------------|
| `padPct` | number | 0       | additional padding as a percentage of the size |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    358](sirepo-plotting-vtk.js.html#line358)

##### Returns:

Type  
[BoxBundle](BoxBundle.html)

#### getActorProperty(name) → {\*}



Gets the value of the actor property with the given name



##### Parameters:

| Name   | Type                                   | Description              |
|--------|----------------------------------------|--------------------------|
| `name` | string | the name of the property |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    367](sirepo-plotting-vtk.js.html#line367)

##### Returns:

Type  
\*

#### setActorProperty(name, value)



Sets the actor property with the given name to the given value



##### Parameters:

| Name    | Type                                   | Description              |
|---------|----------------------------------------|--------------------------|
| `name`  | string | the name of the property |
| `value` | \*     | the value to set         |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    376](sirepo-plotting-vtk.js.html#line376)

#### setColor(color)



Convenience method for setting the color. Uses colorToFloat to convert



##### Parameters:

| Name    | Type                                                                                       | Description |
|---------|--------------------------------------------------------------------------------------------|-------------|
| `color` | string \| Array.\<number\> |             |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    389](sirepo-plotting-vtk.js.html#line389)

#### setMapper(mapper)



Sets the mapper for this bundle as well as the actor



##### Parameters:

| Name     | Type                                                         | Description |
|----------|--------------------------------------------------------------|-------------|
| `mapper` | vtk.Rendering.Core.vtkMapper |             |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    397](sirepo-plotting-vtk.js.html#line397)

#### setSource(source)



Sets the source for this bundle. Also sets the mapper's input connection
to the source's output



##### Parameters:

| Name     | Type                               | Description |
|----------|------------------------------------|-------------|
| `source` | \* | vtk source  |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    406](sirepo-plotting-vtk.js.html#line406)



## BoxBundle

A bundle for a cube source


## Constructor

#### new BoxBundle(labSize, labCenter, transform, actorProperties)

##### Parameters:

| Name              | Type                                                      | Description                                                           |
|-------------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| `labSize`         | Array.\<number\>          | array of the x, y, z sides of the box in the lab                      |
| `labCenter`       | Array.\<number\>          | array of the x, y, z coords of the box's center in the lab            |
| `transform`       | SIREPO.GEOMETRY.Transform | a Transform to translate between "lab" and "local" coordinate systems |
| `actorProperties` | Object                    | a map of actor properties (e.g. 'color') to values                    |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    417](sirepo-plotting-vtk.js.html#line417)



### Methods

#### setCenter(labCenter)



Sets the center of the box



##### Parameters:

| Name        | Type                                             | Description                                                |
|-------------|--------------------------------------------------|------------------------------------------------------------|
| `labCenter` | Array.\<number\> | array of the x, y, z coords of the box's center in the lab |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    443](sirepo-plotting-vtk.js.html#line443)

#### setSize(labSize)



Sets the size of the box



##### Parameters:

| Name       | Type                                             | Description                             |
|------------|--------------------------------------------------|-----------------------------------------|
| `labSize` | Array.\<number\> | array of the x, y, z lengths of the box |

Source:  
-   [sirepo-plotting-vtk.js](sirepo-plotting-vtk.js.html), [line
    451](sirepo-plotting-vtk.js.html#line451)

