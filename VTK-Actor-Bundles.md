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
-   [sirepo-plotting-vtk.js line 428](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L428)


### Members

#### actor :vtk.Rendering.Core.vtkActor

the actor

##### Type:

-   vtk.Rendering.Core.vtkActor

Source:  
-   [sirepo-plotting-vtk.js line 439](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L439)

#### actorProperties :vtk.Rendering.Core.Property

properties of the actor

##### Type:

-   vtk.Rendering.Core.Property

Source:  
-   [sirepo-plotting-vtk.js line 444](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L444)

#### mapper :vtk.Rendering.Core.vtkMapper

a mapper

##### Type:

-   vtk.Rendering.Core.vtkMapper

Source:  
-   [sirepo-plotting-vtk.js line 433](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L433)

#### transform :SIREPO.GEOMETRY.Transform

the transform

##### Type:

-   SIREPO.GEOMETRY.Transform

Source:  
-   [sirepo-plotting-vtk.js line 430](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L430)

### Methods

#### actorBoundingBox(padPct) → {[BoxBundle](BoxBundle.html)}


Builds a wireframe box around this actor, with optional padding


##### Parameters:

| Name     | Type                                   | Default | Description                                    |
|----------|----------------------------------------|---------|------------------------------------------------|
| `padPct` | number | 0       | additional padding as a percentage of the size |

Source:  
-   [sirepo-plotting-vtk.js line 458](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L458)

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
-   [sirepo-plotting-vtk.js line 467](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L467)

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
-   [sirepo-plotting-vtk.js line 476](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L476)

#### setColor(color)

Convenience method for setting the color. Uses colorToFloat to convert

##### Parameters:

| Name    | Type                                                                                       | Description |
|---------|--------------------------------------------------------------------------------------------|-------------|
| `color` | string \| Array.\<number\> |             |

Source:  
-   [sirepo-plotting-vtk.js line 489](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L489)

#### setMapper(mapper)

Sets the mapper for this bundle as well as the actor

##### Parameters:

| Name     | Type                                                         | Description |
|----------|--------------------------------------------------------------|-------------|
| `mapper` | vtk.Rendering.Core.vtkMapper |             |

Source:  
-   [sirepo-plotting-vtk.js line 497](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L497)

#### setSource(source)

Sets the source for this bundle. Also sets the mapper's input connection
to the source's output

##### Parameters:

| Name     | Type                               | Description |
|----------|------------------------------------|-------------|
| `source` | \* | vtk source  |

Source:  
-   [sirepo-plotting-vtk.js line 506](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L506)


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
-   [sirepo-plotting-vtk.js line 524](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L524)


### Methods

#### setCenter(labCenter)

Sets the center of the box

##### Parameters:

| Name        | Type                                             | Description                                                |
|-------------|--------------------------------------------------|------------------------------------------------------------|
| `labCenter` | Array.\<number\> | array of the x, y, z coords of the box's center in the lab |

Source:  
-   [sirepo-plotting-vtk.js line 543](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L543)

#### setSize(labSize)


Sets the size of the box


##### Parameters:

| Name       | Type                                             | Description                             |
|------------|--------------------------------------------------|-----------------------------------------|
| `labSize` | Array.\<number\> | array of the x, y, z lengths of the box |

Source:  
-   [sirepo-plotting-vtk.js line 551](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L551)




## LineBundle

A bundle for a line source defined by two points

## Constructor

#### new LineBundle(labP1, labP2, transform, actorProperties)

##### Parameters:

| Name              | Type                                                      | Description                                                           |
|-------------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| `labP1`           | Array.\<number\>          | 1st point                                                             |
| `labP2`           | Array.\<number\>          | 2nd point                                                             |
| `transform`       | SIREPO.GEOMETRY.Transform | a Transform to translate between "lab" and "local" coordinate systems |
| `actorProperties` | Object                    | a map of actor properties (e.g. 'color') to values                    |

Source:  
-   [sirepo-plotting-vtk.js line 569](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L569)


## PlaneBundle


A bundle for a plane source defined by three points


## Constructor

#### new PlaneBundle(labOrigin, labP1, labP2, transform, actorProperties)

##### Parameters:

| Name              | Type                                                      | Description                                                           |
|-------------------|-----------------------------------------------------------|-----------------------------------------------------------------------|
| `labOrigin`       | Array.\<number\>          | origin                                                                |
| `labP1`           | Array.\<number\>          | 1st point                                                             |
| `labP2`           | Array.\<number\>          | 2nd point                                                             |
| `transform`       | SIREPO.GEOMETRY.Transform | a Transform to translate between "lab" and "local" coordinate systems |
| `actorProperties` | Object                    | a map of actor properties (e.g. 'color') to values                    |

Source:  
-   [sirepo-plotting-vtk.js line 598](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L598)

### Methods

#### setPoints(labOrigin, labP1, labP2)

Set the defining points of the plane

##### Parameters:

| Name        | Type                                             | Description |
|-------------|--------------------------------------------------|-------------|
| `labOrigin` | Array.\<number\> | origin      |
| `labP1`     | Array.\<number\> | 1st point   |
| `labP2`     | Array.\<number\> | 2nd point   |

Source:  
-   [sirepo-plotting-vtk.js line 616](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L616)

#### setResolution(xRes, yRes)

Set the resolution in each direction

##### Parameters:

| Name   | Type                                   | Default | Description                                                           |
|--------|----------------------------------------|---------|-----------------------------------------------------------------------|
| `xRes` | number | 1       | resolution (number of divisions) in the direction of the origin to p1 |
| `yRes` | number | 1       | resolution (number of divisions) in the direction of the origin to p2 |

Source:  
-   [sirepo-plotting-vtk.js line 627](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L627)


## SphereBundle

A bundle for a sphere source

## Constructor

#### new SphereBundle(labCenter, radius, transform, actorProperties)

##### Parameters:

| Name              | Type                                                      | Default | Description                                                           |
|-------------------|-----------------------------------------------------------|---------|-----------------------------------------------------------------------|
| `labCenter`       | Array.\<number\>          |         | center in the lab                                                     |
| `radius`          | number                    | 1       |                                                                       |
| `transform`       | SIREPO.GEOMETRY.Transform |         | a Transform to translate between "lab" and "local" coordinate systems |
| `actorProperties` | Object                    |         | a map of actor properties (e.g. 'color') to values                    |

Source:  
-   [sirepo-plotting-vtk.js line 643](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L643)


### Methods

#### setCenter(labCenter)

Sets the center of the sphere

##### Parameters:

| Name        | Type                                             | Description       |
|-------------|--------------------------------------------------|-------------------|
| `labCenter` | Array.\<number\> | center in the lab |

Source:  
-   [sirepo-plotting-vtk.js line 663](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L663)

#### setRadius(radius)

Sets the radius of the sphere

##### Parameters:

| Name     | Type                                   | Description |
|----------|----------------------------------------|-------------|
| `radius` | number |             |

Source:  
-   [sirepo-plotting-vtk.js line 671](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L671)


#### setRes(thetaRes, phiRes)

Sets the resolution in each angular direction

##### Parameters:

| Name       | Type                                   | Default | Description                   |
|------------|----------------------------------------|---------|-------------------------------|
| `thetaRes` | number | 16      | number of latitude divisions  |
| `phiRes`   | number | 16      | number of longitude divisions |

Source:  
-   [sirepo-plotting-vtk.js line 680](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L680)

