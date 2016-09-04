# Python development

## Get version
```
import pyfvde

pyfvde.get_version()
```

## Open volume
```
import pyfvde


fvde_volume = pyfvde.volume()

fvde_volume.open("image.raw")

fvde_volume.close()
```

The explicit call to fvde_volume.close() is not required.

## Open volume using a file-like object
```
import pyfvde


file_object = open("image.raw", "rb")

fvde_volume = pyfvde.volume()

fvde_volume.open_file_object(file_object)

fvde_volume.close()
```

The explicit call to fvde_volume.close() is not required.

## Also see
```
import pyfvde

help(pyfvde)
help(pyfvde.volume)
```

