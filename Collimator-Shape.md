The following is a piece of code to create a collimator shape and save to an xml file

```
        import numpy as np
        from instrument.geometry.pml import weave
        from instrument.geometry import shapes, operations
        pyramid = shapes.pyramid(thickness="20.*mm", width="20.*mm", height="110.*mm")
        pyramid_along_beam = operations.rotate(pyramid, transversal="1", angle="90.*deg")
        angles = np.arange(-160, 0., 15.)
        pyramids = [operations.rotate(pyramid_along_beam, vertical="1", angle='%s*deg' % a)
                    for a in angles]
        channels = operations.unite(*pyramids)

        hollow_cylinder = operations.subtract(
            shapes.cylinder(radius="55.*mm", height="50.*mm"),
            shapes.cylinder(radius="25.*mm", height="60.*mm"),
            )
        half_cylinder = operations.subtract(
            hollow_cylinder,
            operations.translate(
                shapes.block(height="110*mm", width="110*mm", thickness="110*mm"),
                transversal="-55.*mm",
                )
            )
        all = operations.subtract(half_cylinder, channels)
        text = weave( all, open('collimator.xml', 'wt'), print_docs = False )
```