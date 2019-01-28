Example:

```
    from mccomponents.sample import matter
    structure = matter.loadCif('Cu.cif')
    from mccomponents.sample.diffraction import create_peaks_py
    create_peaks_py('fccCu-peaks_from_cif.py', structure, 300., max_index=5)
```


https://github.com/mcvine/mcvine/pull/359/files#diff-1bc6b9353f9c85ac6cfab5c07d8744a5