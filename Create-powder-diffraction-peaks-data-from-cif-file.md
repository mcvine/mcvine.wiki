Example:

```
    from mccomponents.sample import matter
    structure = matter.loadCif('Cu.cif')
    from mccomponents.sample.diffraction import create_peaks_py
    create_peaks_py('fccCu-peaks_from_cif.py', structure, 300., max_index=5)
```

See also: https://github.com/mcvine/mcvine/blob/2ef5744e7a3b6f97f0093fbb3cf96feb786f25fa/packages/mccomponents/tests/mccomponents/sample/diffraction/fccCu_peaks_from_cif_TestCase.py