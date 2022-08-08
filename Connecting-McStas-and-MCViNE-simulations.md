Often we run beam simulation in McStas, then run sample simulation in MCViNE.
This can be done by the following steps

* add a `Virtual_output` component just before the sample (maybe 15cm), and saving the neutrons before sample.
* use the `mcstas2mcvine` tool (See https://github.com/mcvine/mcstas2mcvine) to convert the mcstas data file to mcvine neutron data file
* use the MCViNE `NeutronFromStorage` component as a source component at the start of sample scattering simulation