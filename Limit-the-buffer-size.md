MCViNE calculates an "optimal" neutron buffer size automatically using a formula that depends on the number of nodes and the memory available on the system. Sometimes the formula does not work and the number it calculates may be too large, causing memory usage problems. In that case, you can limit the maximum buffer size by setting an environment variable. For example, to set the max limit to one million, please do

`$ export MCVINE_MAX_NEUTRON_BUFFER_SIZE=1000000`

The following is helpful in determining the effect of "neutron buffer size" on memory usage. The neutron buffer size is the number of neutrons in the buffer for each core running the mcvine simulation. Each neutron is represented by ~10 doubles. Each double is 8bytes. So the total memory in bytes needed for all neutron buffers is about

    N_parallel_cores X 100 X buffer_size

Please note that you may need memory for things other than the neutron buffer. Some components may need memory to hold data for moderator profile interpolation, or for phonon dispersion interpolation calculation, for example.