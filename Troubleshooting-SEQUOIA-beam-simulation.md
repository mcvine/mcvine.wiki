Sometimes SEQ beam simulation may fail or stall, especially if the number of MC count is large. 
In that case, you can rescue the simulation results by

1. Killing the process if necessary
2. Merge simulated neutrons:
```
$ cd /path/to/sim/_m2sout
$ python -c "from mcni.neutron_storage import merge_and_normalize as man; man('neutrons', '.')"
```
3. Merge monitor outputs:
```
$ python -c "from mcni.components.HistogramBasedMonitorMixin import merge_and_normalize as man; man('IE.h5', '.'); man('mon1-tof.h5', '.'); man('mon2-tof.h5', '.') "
```

This step could be parallalized:

```
$ mpirun -np 10 python -c "from mcni.components.HistogramBasedMonitorMixin import merge_and_normalize as man; man('IE.h5', '.'); man('mon1-tof.h5', '.'); man('mon2-tof.h5', '.') "
```

4. Run post-processing script (assume Ei=100. please change accordingly):
```
$ cd /path/to/sim/
$ python -c "from mcvine.instruments.SEQUOIA import beam_postprocessing as bpp; bpp.run('./_m2sout', './out', 100.)"
```