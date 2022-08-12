Often we run beam simulation in McStas, then run sample simulation in MCViNE.
This can be done by the following steps

* In the mcstas instrument file, add a `Virtual_output` component just before the sample (maybe 15cm), and saving the neutrons before sample. Here is an example

  ```
  Component save_neutrons = Virtual_output(filename="/path/to/output.dat")
  AT(0,0,z_sample-0.15) ABSOLUTE
  ```

* use the `mcstas2mcvine` tool (See https://github.com/mcvine/mcstas2mcvine) to convert the mcstas data file from Virtual_output component to mcvine neutron data file
* use the MCViNE `NeutronFromStorage` component as a source component at the start of sample scattering simulation