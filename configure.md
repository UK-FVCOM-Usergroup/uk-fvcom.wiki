
# Configuration

Some aspects of the configuration of FVCOM are outlined below. This includes configuring the model grid, its open boundaries and the surface forcing. The configuration steps outlined here often make use of the ([FVCOM matlab toolbox](Tools#fvcom-toolbox)) which simplifies the processes. Where appropriate, example code is included to show how to use the relevant tools. Elsewhere, the functions which are required are enumerated instead.

## Grids
  * [Setting up an unstructured grid in SMS](grid)
  * [Scale considerations in grids](grid_scale_considerations)

## Open boundaries
  * [Generating open boundary forcing for tides only and tides and mean flow](boundary_conditions_tide_velocity)
  * [Generating open boundary forcing for temperature and salinity](boundary_conditions_ts)
  * [Generating the necessary files to create mean flow at the boundaries](mean_flow_output)

## Surface forcing
  * [WRF model configuration for surface forcing](surface_forcing_WRF)
  * [Using NCEP reanalysis II atmospheric forcing to create surface forcing](surface_forcing_NCEP)
  * [Using Met Office Unified Model atmospheric forcing to create surface forcing](surface_forcing_MetUM)


## Rivers
  * [Generating the necessary files to input river discharge at specific nodes](river_input)

## Groundwater
  * [Generating variable groundwater input at specific nodes](groundwater)

## Nesting and outputs
  * [Description of nesting requirements/procedures to use structured grid model ouputs](nesting)
  * [Configuration of the probes for output time series](probes)
  * [Outputting a subdomain of the main model domain](subdomain)

## FVCOM-FABM (ERSEM)
  * [Running FVCOM-FABM](fvcom-ersem)

## Lagrangian particles
  * [Offline Lagrangian run](offline_lagrangian)
  * [PyLag](PyLAG)

## Tidal turbines
  * [Configuring the momentum sink paramaterisation](tidal_turbine)

## Sediment transport
  * [Configuring sediment transport](sediment_transport)

## Tips
  * [Stability and configuration](crash) - A list of tips on configuring FVCOM.
  * [Domain examples](domain_tests) - Summary of domain setup checks
  * [Nested Domain examples](Locate_domain) - Summary of steps to generate a high res nested domain
  * [Semi-Implicit](semi_implicit) - Considerations for using semi-implicit option
