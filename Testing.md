### Introduction
There are more than 150 automated tests supplied with the library. The tests are located in two directories:
* [tests](https://github.com/prochitecture/bpypolyskel/tree/master/tests): the tests generated out of OpenStreetMap footprints located at [misc/testing/osm/tests](https://github.com/prochitecture/bpypolyskel/tree/master/misc/testing/osm/tests)
* [tests_special](https://github.com/prochitecture/bpypolyskel/tree/master/tests_special): the tests created manually to test rectangular footprints

It's required to install _pytest_ and a couple of plugins for it to run the automated tests

### Installation
```
pip install -U pytest
pip install pytest-timeout
pip install pytest-dependency
```

### Running the tests
```
cd path/to/bpypolyskel
python -m pytest tests
python -m pytest tests_special
```

### Generating tests out of OpenStreetMap footprints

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