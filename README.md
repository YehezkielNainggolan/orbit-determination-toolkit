# Orbit Determination Toolkit

Python tools for orbit propagation, reference frame transformation, and orbit determination (OD) from satellite tracking data.

## Modules

| Module | Description | Status |
|---|---|---|
| `p1-sgp4-frames` | SGP4 propagation with TEME to ITRF to geodetic conversion, validated against Skyfield | In progress |

## Validation

Results are compared against independent references and reported as position RMS over defined arcs:

- Skyfield and GMAT for propagation and frame transformations

## Repository Structure

```
.
+-- p1-sgp4-frames/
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

## References

- Vallado, *Fundamentals of Astrodynamics and Applications*
- IERS Conventions (2010)

## Author

Yehezkiel Nainggolan, Geomatics Engineer
[LinkedIn](https://www.linkedin.com/in/yehezkiel-nainggolan-031552349/)
