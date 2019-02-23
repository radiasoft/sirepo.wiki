A planar mirror is the simplest reflecting element in SRW.
Surface roughness may be included via the field **Height Profile Data File**.

The planar mirror in Sirepo provides an interface to the SRWLOptMirPl object in the Python interface to SRW in [srwlib.py](https://github.com/ochubar/SRW/blob/master/env/work/srw_python/srwlib.py#L3457-L3500).

The orientation of the mirror may be set by entering the **Grazing angle**, and then autocomputing the normal vector, either for horizontal or vertical orientation, or the normal vector may be entered directly, by selecting "None" in the **Auto-compute Vectors** menu.

The **outward normal vector** determines the parameters _nvx, _nvy, and _nvz, whereas the **Central tangential vector**
determines the parameters _tvx and _tvy.