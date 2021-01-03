Uncomment the following lines in the modules [action/volume/roof_hipped.py](https://github.com/vvoovv/blender-osm/blob/dev/action/volume/roof_hipped.py) and [action/volume/roof_hipped_multi.py](https://github.com/vvoovv/blender-osm/blob/dev/action/volume/roof_hipped_multi.py)

```python
from util.debug import dumpInputHippedRoof
```
in the beginning of the modules
and
```python
dumpInputHippedRoof(verts, firstVertIndex, numPolygonVerts, None, unitVector)
return
```
in the middle of the modules