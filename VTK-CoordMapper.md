## CoordMapper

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
-   [sirepo-plotting-vtk.js line 694](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L694)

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
-   [sirepo-plotting-vtk.js line 704](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L704)


#### buildBox(labSize, labCenter, actorProperties) → {[BoxBundle](VTK-Actor-Bundles#boxbundle)}

Builds a box

##### Parameters:

| Name              | Type                                             | Description                                                |
|-------------------|--------------------------------------------------|------------------------------------------------------------|
| `labSize`         | Array.\<number\> | array of the x, y, z sides of the box in the lab           |
| `labCenter`       | Array.\<number\> | array of the x, y, z coords of the box's center in the lab |
| `actorProperties` | Object           | a map of actor properties (e.g. 'color') to values         |

Source:  
-   [sirepo-plotting-vtk.js line 715](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L715)

##### Returns:

Type  
[BoxBundle](VTK-Actor-Bundles#boxbundle)

#### buildLine(labP1, labP2, actorProperties) → {[LineBundle](VTK-Actor-Bundles#linebundle)}


Builds a line


##### Parameters:

| Name              | Type                                             | Description                                        |
|-------------------|--------------------------------------------------|----------------------------------------------------|
| `labP1`           | Array.\<number\> | 1st point                                          |
| `labP2`           | Array.\<number\> | 2nd point                                          |
| `actorProperties` | Object           | a map of actor properties (e.g. 'color') to values |

Source:  
-   [sirepo-plotting-vtk.js line 726](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L726)

##### Returns:

Type  
[LineBundle](VTK-Actor-Bundles#linebundle)


#### buildPlane(labOrigin, labP1, labP2, actorProperties) → {[PlaneBundle](VTK-Actor-Bundles#planebundle)}

Builds a plane

##### Parameters:

| Name              | Type                                             | Description                                        |
|-------------------|--------------------------------------------------|----------------------------------------------------|
| `labOrigin`       | Array.\<number\> | origin                                             |
| `labP1`           | Array.\<number\> | 1st point                                          |
| `labP2`           | Array.\<number\> | 2nd point                                          |
| `actorProperties` | Object           | a map of actor properties (e.g. 'color') to values |

Source:  
-   [sirepo-plotting-vtk.js line 738](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L738)

##### Returns:

Type  
[LineBundle](VTK-Actor-Bundles#planebundle)


#### buildSphere(labCenter, radius, actorProperties) → {[SphereBundle](VTK-Actor-Bundles#SphereBundle)}

Builds a sphere

##### Parameters:

| Name              | Type                                             | Description                                        |
|-------------------|--------------------------------------------------|----------------------------------------------------|
| `labCenter`       | Array.\<number\> | center in the lab                                  |
| `radius`          | number           |                                                    |
| `actorProperties` | Object           | a map of actor properties (e.g. 'color') to values |

Source:  
-   [sirepo-plotting-vtk.js line 749](https://github.com/radiasoft/sirepo/blob/6832f058e17bbce2f070e45eddc2e5e896b3310f/sirepo/package_data/static/js/sirepo-plotting-vtk.js#L749)

##### Returns:

Type  
[SphereBundle](VTK-Actor-Bundles#SphereBundle)
