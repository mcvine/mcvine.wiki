Sometimes SEQ beam simulation may fail or stall, especially if the number of MC count is large. 
In that case, you can rescue the simulation results by

1. Killing the process if necessary
2. Merge simulated neutrons:
```
$ cd /path/to/sim/_m2sout
$ python -c "from mcni.neutron_storage import merge_and_normalize as man; man('neutrons', '.')"
```