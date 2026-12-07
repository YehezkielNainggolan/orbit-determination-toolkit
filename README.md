# Orbit Determination Toolkit

Python tools for orbit propagation, reference frame transformation, and orbit determination (OD) from satellite tracking data.

## Modules

| Module | Description | Status |
|---|---|---|
| `p1-sgp4-frames` | SGP4 propagation with TEME to ITRF to geodetic conversion, validated against Skyfield | In progress |
| `p2-numerical-propagator` | Numerical propagator with J2 to full gravity field, drag, solar radiation pressure, Sun and Moon perturbations | Planned |
| `p3-batch-ls-od` | Batch least-squares OD from SLR and GNSS observations, with residual and covariance analysis | Planned |
| `p4-altimetry-orbit-error` | Impact of radial orbit error on satellite altimetry (Sentinel-6) | Planned |

## Validation

Results are compared against independent references and reported as position RMS over defined arcs:

- Skyfield and GMAT for propagation and frame transformations
- IGS SP3 precise orbits for GNSS satellites
- Copernicus POD precise orbits for Sentinel missions

## Repository Structure

```
.
+-- p1-sgp4-frames/
+-- p2-numerical-propagator/
+-- p3-batch-ls-od/
+-- p4-altimetry-orbit-error/
+-- notes/            # technical notes
+-- data/             # local data, not tracked
```

## Getting Started

```
conda create -n od python=3.11
conda activate od
pip install numpy scipy pandas matplotlib astropy sgp4 skyfield pyproj jupyterlab
```

## Data Sources

- CelesTrak (TLE)
- IERS (Earth orientation parameters)
- IGS / NASA CDDIS (SP3 orbits, SLR data)
- Copernicus POD Service (Sentinel precise orbits)

## References

- Vallado, *Fundamentals of Astrodynamics and Applications*
- Montenbruck and Gill, *Satellite Orbits*
- Tapley, Schutz and Born, *Statistical Orbit Determination*
- IERS Conventions (2010)

## Author

Yehezkiel Nainggolan, Geomatics Engineer
[LinkedIn](https://www.linkedin.com/in/yehezkiel-nainggolan-031552349/)
