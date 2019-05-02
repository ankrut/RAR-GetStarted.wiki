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

* `m` (double) is the DM particle mass (**default** `[]`, a proper value may be required for post-processing)
* `beta0` (double) is the central temperature parameter
* `theta0` (double) is the central degeneracy parameter
* `W0` (double) is the central cutoff parameter

Those 4 parameters are the essential RAR model parameters.

### metric potential
Another physical parameter is `nu0`, the metric potential of the 00-component at the center. Although it is not necessary for the mass distribution solutions the actual value depends on the constraint. A common physically plausibal constraint is the Schwarzschild constraint at a border radius, i.e. where the vacuum solution starts. This is the default case. Another interesting case is at the plateau (defined at the minimum in the mass derivative plot) which mimics a vacuum solution for a relatively wide range. Otherwise a *box* (or sphere) with given radius is sometimes imposed.

* `nu0` (**default** `'Schwarzschild-surface'`) describes the central metric potential. The following input types as well as few shorthand keyowrds are available
   * `double` sets a given value (may be not physical)
   * `function_handle` of the type `(obj) => double`
   * `'Schwarzschild-surface'`
   * `'Schwarzschild-plateau'`
   * `'box'`
* `R` (double) is the size of a *box* (i.e radius of a sphere) in system specific units and is required if `nu0 = 'box'`

### ODE solver
Apart from the physical parameters there are a couple of numerical parameters necessary for the ODE solver. All of them are optional and their default values are sufficient for most cases. However, in some cases it may be necessary vary them. The available numerical parameters are

* `odeSolver` (**default** `'logarithmic'`) is an *engine* for the ODE solver --- see below for details
* `ics` (**default** `'auto'`) describes the initial conditions --- see below for details
* `xmin` (**default** `'auto'`) is the starting radius (in specific system units)
* `xmax` (**default** `1E20`) is the ending radius (in specific system units). The solver stops either when the radius reaches the surface radius or `xmax`.
* `AbsTol` (**default** `1E-16`) is the absolute error
* `RelTol` (**default** `1E-6`) is the relative error
* `numPoints` (**default** `500`) is the number of points for the trapezodial integration
* `tol` (**default** `1E-15`) is an accuracy parameter for `ics = 'auto'` and/or `xmin = 'auto'`

The crucial numerical parameter is `odeSolver` which describes what engine for the ODE solver should be used. To avoid confusion what is meant with *engine* it is not related to which algorithm is used. Here `ode45` is always used. Instead here is meant primarly the choice of coupled system of variables implying also their scaling (e.g linear or logarithmic). Important is also the integration variable (i.e. radius) and its scaling. Since the radius covers a range over many orders of magnitude it is convenient to consider the logarithmic scale for the radius. This is usually true also for other variables. The list of available `odeSolver` keywords is

* `odeSolver` (**default** `'logarithmic'`) 
   * `'logarithmic'`: all variables are calculated in the logarithmic scale. Usually best accuracy, performance, and memory efficency.
   * `'linear'`: all variables are calculated in the linear scale. Usually worst accuracy, performance, and memory efficency.
   * `logR`: only the radius is calculated in the logarithmic scale
   * `log-alpha`: (**experimental!!!**) instead of the difference `nu(r) - nu0` the relativistic chemical potential `alpha(r)` is calculated. This seems to be as good as `logarithmic` accuracy, performance, and memory efficency. Additionally it resolves with better accuary the surface region. Note that it may be necessary to decrease 'RelTol' in order to obtain the full solution. For to high values the ODE solver sometimes stops at the plateau.
   * `log-alpha2`: (**experimental!!!**) Similar to `log-alpha` but requires the additional numerical parameter `odeEventOffset` which sets a threshold for `alpha(r)`. For `alpha(r) < odeEventOffset` the ODE solver stops. This may be slightly more stable or at least provides more control in contrast to `log-alpha` with in implicit `odeEventOffset = 0`
* `odeEventOffset` (**default** `1E-12`) required for `odeSolver = 'log-alpha2'`

The optional parameters `ics` and `xmin` have `'auto'` as their default values. What exactly is meant here and which alternatives are possible will be explained in next.

### initial condition
The ODE solver tries to compute the solution for a coupled system of `nu(r) - nu0` and `M(r)/r` where `nu(r)` is the metric potential, `M(r)` is the enclosed mass within the radius `r` and `nu0` is the central metric potential. To be precise `g00 = exp(2 nu(r))`. It turned out that it is very convenient to calculate those magnitudes. Note that the difference `nu(r) - nu0` is calculated, reflecting that `nu0` is not strictly necessary. Also it is numerically better to calculate the compactness `M(r)/r`. Note that `M(r)/r` is short form here and implies that mass and radius are in units of the specific unit system. Hence, intial conditions contain a lot of physics and should be chosen with care. Nevertheless, a few shorthands are available which represent common physical scenarios.

* `ics` (**default** `'auto'`)
  * `'auto'` calculates regular initial conditions depending on `tol`. Note that regular conditions are defined for `r=0` but numerically impossible to resolve due to *division by zero*. It is therefore convenient to choose `xmin` very small but greater then `0`. The values for the initial condition then are approximated by a homogeneous body which is an appropiate description of the central region. It is recommended to set `xmin = 'auto'` similar to `ics = 'auto'` to make life simpler. The only necessary parameter is then `tol` which should be not less then `eps`.
   * `'xmin'` calculates regular initial conditions depending on the given value of 'xmin'
   * `'bh` calculates the DM mass distribution in the presence of a central black hole (BH). In this case `xmin` is set to 3 Schwarzschild radii, i.e. the ISCO radius for massive particles, and the initial condition is constraint at that radius such that  `nu(r) - nu0` and `M(r)/r` match with the solutions for a BH.
* `MBH` is the mass of the central BH, required for `ics = 'bh'`

# Properties

## data
Contains the model parameter and computed variables. In summary these are 

* `m` (**default** `[]` unless a value was set)
* `beta0`
* `theta0`
* `W0`
* `radius` is the radius (i.e. integration variable)
* `mass` is the enclosed mass `M(r)` within a radius `r`
* `potential` is the difference `nu(r) - nu0` where `nu(r)` is defined through `log g00 = 2 nu(r)` and `g00` is the 00-component of the metric potential

Note that the 4 RAR parameters are sufficient to describe a mass distribution. The *solution* resembled by `radius`, `mass`and `potential` are the output of the ODE solver. All other information can be computed by the stored parameters and variables. Nevertheless, it is convenient to store further information (i.e. cache) which are often of interest and/or may require relatively a lot of computation time. These are

* `nu0` is the central metric potential (depends on the given contraint)
* `density` (cached) is the density `rho(r)`
* `pressure` (cached) is the pressure `P(r)`

There can be more data depending on model parameter.

* `R` is the size of a *box* (i.e. the radius of a sphere) if `nu0 = 'box'`
* `MBH` is the mass of a central BH (in kg) if `ics = 'bh'`

All variables (except potential) are stored in system specific units if not explicitely specified. A transformation into a common unit system like SI or typical astrophysical units can be done via the axes package (see below).

# Methods
`lib.model.cRAR.profile` is an extension of `lib.profile.container` and therefore has the same methods: `get`, `set`, `copy`, `save` and `load`.

## calc
`calc` is the only specific method of `lib.model.cRAR.profile`. It is called in the `constructor` if `model` is provided. For details see above.

# Packages
The `lib.model.cRAR` folder contains several packages for post-processing such as mappings, scalings, extracting information about particular points like *core*, *plateau*, *halo* and *surface*. Those tools can be used for constraining a solution and find the corresponding parameters.

## map
This package provides several predefined mappings of the type `lib.profile.mapping`. All return values are in a specific unit system. The scale packages allow to transform from that specific unit system into more common one (see below). Also each mapping stores the corresponding label of the variable, accessible by the `label` property.

* `acceleration` returns the acceleration of a test particle on a circular orbit at radius `r`
* `celerity` returns the proper velocity of a test particle on a circular orbit at radius `r`
* `chemicalPotential` returns the chemical potential with rest-mass `alpha(r)`
* `compactness` returns `M(r)/r`
* `cutoff` returns the cutoff variable `W(r)`
* `cutoffDiff` returns the derivative of `W(r)`, i.e. `dW/dr`
* `degeneracy` returns the degeneracy variable `theta(r)`
* `degeneracyDiff` returns the derivative of `theta(r)`, i.e. `dtheta/dr`
* `density` returns the DM density
* `dlnrhodlnr` returns the derivative of the density in the logarithmic scale. (read `d log(rho) / d log(r)`)
* `dnudlnr` returns the derivative of `nu(r)` with respect to the logarithm of the radius. (read `d nu(r) / d log(r)`)
* `effectiveVelocityDispersion` returns `sqrt(P(r) r³/M(r))`
* `escapeEnergy` returns the escape energy necessary for a test particle at radius `r`
* `g00` returns the 00-component of the metric, i.e. `g00 = exp(2 nu(r))`
* `g11` returns the 11-component of the metric, i.e. `g11 = 1/sqrt(1 - M(r)/r)`
* `mass` returns the enclosed mass `M(r)` within the radius `r`
* `massDiff` returns the derivative of the mass `dM/dr`
* `particleDensity` returns the particle density `n(r)`
* `particleNumber` returns the particle number `N(r)`
* `potential` returns the difference `nu(r) - nu0`
* `potentialDiff` returns the derivative of `nu(r)`, i.e. `dnu/dr`
* `pressure` returns the DM pressure
* `radius` returns the radius `r`
* `temperature` returns the temperature `T(r)`, i.e. `beta(r)`
* `temperatureDiff` returns the derivative of `beta(r)`, i.e. `dbeta/dr`
* `velocity` returns the circular velocity `v(r)` in a local frame at radius `r`
* `velocityDispersion` returns `sqrt(P(r)/rho(r))`

For better performance it is convenient map the cached values of `density` and `pressure`.

* `cache.density` returns the cached density `rho(r)`
* `cache.pressure` returns the cached pressure `P(r)`

It is also possible to map whole profiles. However, this feature is **experimental**! Currently only `lib.model.Schwarzschild` is provided.

* `schwarzschild` returns a `lib.model.Schwarzschild` profile for the central BH if `ics = 'bh'` has been set for the DM profile

### example
``` matlab
MAP = lib.require(@lib.model.cRAR.map);
profile = lib.model.cRAR.profile(...);
r = MAP.radius.map('data', profile);

MAP.radius.label
// => 'r'
```

## scale
The scale package provides a couple of sub-packages, each for a specific unit system as explained further in next.

### raw
This represents the specific unit system of the RAR model. Thus, mappings of the unit system don't actually rescale because the scaling factor is always `1`. But this sub-package provides the corresponding labels for the scaling factors. Available are

* `acceleration`
* `density`
* `mass`
* `massDiff`
* `particleDensity`
* `particleNumber`
* `pressure`
* `radius`
* `radiusInverse`
* `temperature`
* `velocity`

Note that some veriables are defined as *dimensionless* such as `potential`, `degeneracy` and `cutoff`.

### astro
* `degeneracyDiff`
* `density`
* `mass`
* `massDiff`
* `particleDensity`
* `particleMass`
* `potentialDiff`
* `pressure`
* `radius`
* `temperatureDiff`
* `velocity`

### center
This package provides the scaling factors necessary to rescale the variables relative to their *central* values if possible (i.e. not zero). Available mappings are

* `degeneracy`
* `density`
* `pressure`

### core, plateau, halo
These packages provide the scaling factors necessary to rescale the variables relative to their *core*, *plateau* and *halo* values. Available mappings are

* `compactness`
* `density`
* `mass`
* `potential`
* `pressure`
* `radius`
* `velocity`

**note**: depending on the model paremeter it is possible that there is no clear defined *halo* and *plateau*.


### surface
This package provides the scaling factors necessary to rescale the variables relative to their *surface* values. Available mappings are

* `mass`
* `radius`
* `velocity`

**note**: the *surface* here is defined at the last point in the data set (e.g. at the largest given radius). This is not necessary in agreement of the definition of the surface where the density drops to zero. This can happen if a too low value for `xmax` has been set.

## axes
The axes package is probably the most important package for the productive case. It is mainly a combination of the *map* and *scale* packages. If you want the result in SI unit use the *axes.SI* package, for astro-physical units use *astro.astro* package, for system specific units use *astro.raw package, etc. Every mapping has also a label, consisting of the variable symbol (e.g. `r`) and the scaling factor if evailable (e.g. 'pc'), which can be used e.g for plot labels.

### raw
The raw axes actually do not rescale (scalefactor is unity) but they contain the label. Supported axes are (so far):

* `compactness`
* `cutoff`
* `degeneracy`
* `degeneracyDiff`
* `density`
* `mass`
* `massDiff`
* `potential`
* `pressure`
* `radius`
* `velocity`
* `velocityDispersion`

### SI
* `acceleration`
* `compactness`
* `cutoff`
* `degeneracy`
* `degeneracyDiff`
* `density`
* `mass`
* `massDiff`
* `particleNumber`
* `potential`
* `pressure`
* `radius`
* `velocity`
* `velocityDispersion`

### astro
* `degeneracyDiff`
* `density`
* `mass`
* `massDiff`
* `pressure`
* `radius`
* `velocity`
* `velocityRMS`

### center
* `degeneracy`
* `density`
* `pressure`

### core, plateau, halo
* `compactness`
* `degeneracy`
* `density`
* `mass`
* `potential`
* `pressure`
* `radius`
* `velocity`

### natural
* `velocity`

## anchor
In the *anchor* package are particular *points* of interest defined, such as center, core, plateau, halo and surface. Each of those depends on the curve as a basis. The mostly used basis is the rotation curve (radius vs. velocity). The core is then defined at the maximum just before the plateau which is defined at the lowest minimum (usually the first minimum). The halo is then defined at the first maximum after the plateau. Other interesting and usefull bases are the mass curve (radius vs. mass), degeneracy curve (radius vs. degeneracy), compactness (radius vs. compactness) and potential (radius vs. nu). Each core, plateau and halo defined on the basis of one of those curves has a corresponding prefix. Supported *anchors* are

* `compactness_core`
* `compactness_halo`
* `compactness_plateau`
* `degeneracy_core`
* `degeneracy_halo`
* `degeneracy_plateau`
* `mass_core`
* `mass_halo`
* `mass_plateau`
* `potential_core`
* `potential_halo`
* `potential_plateau`
* `velocity_core`
* `velocity_halo`
* `velocity_plateau`

Additionally there is support for

* `center`
* `surface`

**note**: the *surface-anchor* is defined at the last point in the data set (e.g. at the largest given radius). This is not necessary in agreement of the definition of the surface where the density drops to zero. This can happen if a too low value for `xmax` has been set.

## find
This package uses the `lib.fitting` package.