From MICAS furnace example

## sample assembly
```
<?xml version="1.0"?>

<!DOCTYPE SampleAssembly>

<SampleAssembly 
   name="withmicasfurnace" 
   max_multiplescattering_loops_among_scatterers="5"
   max_multiplescattering_loops_interactM_path1="1"
   min_neutron_probability="1e-5"
   >
...
</SampleAssembly>
```
This limits the maximum number of scatterings among scatters to 5 times.


## Within a scatterer

```
<homogeneous_scatterer 
   mcweights="0, 0.3, 0.7"
   max_multiplescattering_loops="1"
   packing_factor="1.0"
   >

...

</homogeneous_scatterer>

```
