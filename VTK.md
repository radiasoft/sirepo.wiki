_in progress_

VTK is open-source 3D rendering code authored by [KitWare](https://www.kitware.com/). We use it to visualize particle trajectories in [WarpVND](https://github.com/radiasoft/sirepo/wiki/Warp-VND), magnets in [Radia](https://github.com/radiasoft/sirepo/wiki/Radia), and beamlines in [SRW](https://github.com/radiasoft/sirepo/wiki/Synchrotron-Radiation-Workshop-%28SRW%29) and [OPAL](https://github.com/radiasoft/sirepo/wiki/OPAL). Many upcoming projects also feature 3D visualization.

VTK is available in several languages.  Development is most active in [C++](https://gitlab.kitware.com/vtk/vtk); it can be useful as a guide to its capabilities. We use the [javascript](https://kitware.github.io/vtk-js/api/) version, which though it lags C++, is still under very active development, often releasing several updates in a day. We wait on major versions ("x" of "x.y.z") (or soon thereafter).

We have wrapped common VTK code in our own [classes](https://github.com/radiasoft/sirepo/blob/master/sirepo/package_data/static/js/sirepo-plotting-vtk.js) for ease of reuse across apps; see the documentation below.

## API
- [[VTKUtils]]
- [[VTKScene]]
- [[Actor Bundles]]
- [[CoordMapper]]
- [[ViewPortObject]]


Also see [sirepo-geometry.js](https://github.com/radiasoft/sirepo/blob/master/sirepo/package_data/static/js/sirepo-geometry.js)sirepo-geometry.js




