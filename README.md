# GB25Artifacts

Data artifacts for [GB-25](https://github.com/glwagner/GB-25) global ocean simulations at 1/6° resolution.

## Files

### `bathymetry_sixth_degree.jld2` (21 MB)

Seafloor depth (bottom height) regridded from ETOPO1 bathymetry onto a 1/6° (2304 × 1152) latitude-longitude grid covering 0–360°E, 80°S–80°N.

**Contents:**
- `bottom_height`: bathymetry array (2304 × 1152), values in meters (negative = ocean depth)
- `Nx`, `Ny`: grid dimensions
- `latitude`, `longitude`: domain bounds

Generated with `NumericalEarth.regrid_bathymetry()`.

### `ecco2_initial_conditions_sixth_degree.jld2` (811 MB)

Temperature and salinity initial conditions from ECCO2 (Estimating the Circulation and Climate of the Ocean, Phase 2) on a 1/6° grid with 20 vertical levels spanning 0 to 4000 m depth. Snapshot date: 2023-03-06.

**Contents:**
- `T`: temperature (2304 × 1152 × 20), in °C
- `S`: salinity (2304 × 1152 × 20), in PSU
- `Nx`, `Ny`, `Nz`: grid dimensions
- `latitude`, `longitude`: domain bounds
- `date`: snapshot date

## Download

Data files are attached to [Releases](https://github.com/glwagner/GB25Artifacts/releases).
