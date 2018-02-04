- related: [[graphic design on Linux]]

I'd really like to replicate the likes of [this](https://twitter.com/beesandbombs/status/959802129841049602/), but don't want to use Processing (and don't think Blender would suit it)

- Python: class for two interlocked square tori, then have them rotate about the plane, then give the tori elements their own rotation? seems so simple! unsure what libraries to use (vispy? write it all from scratch? tkinter viewer?)
  - [here](https://github.com/kms70847/Animation/blob/master/src/Turning_Torus/test.py)'s one rotating torus with PIL (well, I think 'a point cloud' is more accurate)
    - I presume the slow phasing out ('backface culling') of points that are behind other points would just be replaced by a Boolean visibility if rendering solid polyhedra (e.g. 2 square tori)
- Julia: would be nice, but not sure how to go about it with types cf. classes, not sure in general about graphics

## See also

- someone did [this](https://github.com/esperanc/pyprocessing/wiki) but it's just 2D by the looks of it