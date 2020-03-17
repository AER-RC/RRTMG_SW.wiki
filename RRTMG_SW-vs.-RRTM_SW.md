Key differences between RRTMG_SW and RRTM_SW are:

* RRTMG_SW uses a two-stream algorithm for multiple scattering, and RRTM_SW uses DISORT; Reference: Oreopoulos and Barker (1999).
* RRTMG_SW uses reduced set of *g*-intervals (112) for integration over extinction in each band relative to full set of *g*-intervals used in RRTM_SW (224).
* RRTMG_SW includes McICA (Monte-Carlo Independant Column Approximation) capability to represent sub-grid cloud variability with random, maximum-random and maximum options for cloud overlap; References: Barker et al. (2003), Pincus *et al.*, JGR, (2003); RRTM_SW does not include McICA and does not have cloud fraction capability; it is limited to clear or fully overcast cloud conditions.
* RRTMG_SW coding has been reformatted to use many `FORTRAN90` features.
* RRTMG_SW can be used as a callable subroutine and adapted for use within global or regional models.
* RRTMG_SW can optionally read the required input data either from a netCDF file or from the original RRTM_SW source data statements.
* RRTMG_SW can treat solar variability based on the NRLSSI2 solar model.

