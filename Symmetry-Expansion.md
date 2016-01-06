## Expanding Axisymmetric Models

You can expand axisymmetric models with the swep command in CGX 2.10. You have to use 2D-output in CCX.

    swep <2Dset> <3Dset> rot <angle> <div>

Set `<2Dset>` is swept together with the results and then deleted. The new elements are stored in `<3Dset>`. If you want to keep the 2D elements, then you have to create a copy first and make sure not to sweep the set `all`.

## Expanding Mirror Symmetry
