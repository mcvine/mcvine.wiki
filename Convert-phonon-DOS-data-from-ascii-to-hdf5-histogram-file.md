```
from mccomponents.sample.phonon import read_dos
doshist = read_dos.doshist_fromascii( path, x_unit=’meV’ )
import histogram.hdf as hh
hh.dump(doshist, ‘dos.h5’)
```