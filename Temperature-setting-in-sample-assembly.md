To set temperature to 102 Kelvin, add the following to a sample assembly xml file

`<Environment temperature="102*K"/>`

<br>
<br>

Here is an example `sampleassembly.xml` file that explicitly set temperature.

```
<?xml version="1.0"?>

<!DOCTYPE SampleAssembly>

<SampleAssembly name="fccNi-plate-sampleassembly">
  
  <PowderSample name='fccNi-plate' type='sample'>
    <Shape>
      <block width="6*cm" height="10*cm" thickness="0.1*cm" />
    </Shape>
    <Phase type="crystal">
      <ChemicalFormula>Ni</ChemicalFormula>
      <xyzfile>Ni.xyz</xyzfile>
    </Phase>
  </PowderSample>
  
  <LocalGeometer registry-coordinate-system="InstrumentScientist">
    <Register name="fccNi-plate" position="(0,0,0)" orientation="(0,0,0)"/>
  </LocalGeometer>

  <Environment temperature="300*K">
  </Environment>

</SampleAssembly>
```