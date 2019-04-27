# Constructor
A new instance of the `lib.model.cRAR.profile` type is created by

``` matlab
lib.model.cRAR.profile();
```

It is also possible to add model parameters, e.g.

``` matlab
lib.model.cRAR.profile('model', model);
```

where `model` is a flat structure with the following properties

* `m` is the DM particle mass (optional, but may be required is some post-processing)
* `beta0` is the central temperature parameter
* `theta0` is the central degeneracy parameter
* `W0` is the central cutoff parameter


# Properties

# Methods