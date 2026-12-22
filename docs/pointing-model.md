# Pointing model

Copyright (c) 2026 Ajai Sehgal. All rights reserved.

The coefficients in AMO Pointing are defined by the equations in this
note. They are derived from small-angle rotations of the mount axes and from
the standard refraction formula cited below. They are not taken from a
commercial product's manual, file format, or command language.

## Residuals

Each sample compares a plate-solved sky position with the position the mount
reported. Residuals are **mount minus solved**, in arcseconds on the sky.

Hour angle is positive west: `HA = LST − RA`, wrapped to (−12 h, +12 h].
Azimuth is from north toward east. Declination and latitude are signed
(negative in the south). Longitude is east-positive.

For an equatorial mount, at the solved declination δ:

```
ξ = (HA_mount − HA_solved) · cos δ
η = Dec_mount − Dec_solved
```

with both differences converted to arcseconds before the cosine is applied.
ξ is the sky displacement toward increasing hour angle. η is the sky
displacement toward increasing declination. Points within 0.5° of either
celestial pole are left out of a fit, because hour angle is singular there.

For an alt-az mount, at the solved elevation E:

```
ξ = (Az_mount − Az_solved) · cos E
η = El_mount − El_solved
```

Azimuth differences are wrapped to (−180°, +180°]. Points within 0.5° of
the zenith are left out.

The same equations are used in both hemispheres. Latitude enters only the
flexure terms, the horizon, and refraction.

## Pier side

On a German equatorial, `pier west` means the telescope is west of the pier
and the sign below is +1. `pier east` uses −1. A fork and an alt-az mount
have no pier side; the sign is +1.

## Fit

The model is linear in the coefficients:

```
ξ = Σ c_k · ξ_k(position)
η = Σ c_k · η_k(position)
```

`c_k` is in arcseconds, except the refraction scale, which is dimensionless.
Both axes are stacked into one system and solved by singular-value
decomposition (not by the normal equations). Weights are relative. Parameter
variances are scaled by the post-fit residual variance of a unit-weight
observation. Degrees of freedom are `2 · N_inliers − N_free`.

A term may be omitted, left free, or held at a value. Held terms are
subtracted before the decomposition and are not free parameters.

## Equatorial basis

`H` is the solved hour angle, `δ` the solved declination, `φ` the latitude,
`s` the pier sign. A positive coefficient produces the `(ξ, η)` below, in
arcseconds when the coefficient is in arcseconds.

| Term | ξ | η | Meaning |
| --- | --- | --- | --- |
| IH | cos δ | 0 | Hour-angle index. Positive IH: the mount's hour angle reads high. |
| ID | 0 | 1 | Declination index. |
| CH | s | 0 | Collimation of the optical axis against the declination axis. On the sky this is a constant ξ; in hour angle it is `CH / cos δ`. The sign reverses on a German-equatorial flip. |
| NP | s · sin δ | 0 | Polar axis and declination axis not at a right angle. Equivalent hour-angle term `NP · tan δ`, with the pier sign. |
| DNP | sin δ | 0 | Same shape as NP with no pier reversal. |
| MA | cos H · sin δ | −sin H | Rotation of the mount about the meridian axis (the direction of HA = 0 on the celestial equator), right-handed, by `MA`. In the north this is the east-west component of polar misalignment: positive MA places the mount's polar axis east of the true pole. |
| ME | −sin H · sin δ | −cos H | Rotation about the east axis by `ME`. In the north, positive ME places the mount's polar axis below the true pole (elevation too low). The opposite of the elevation error is the adjustment: a mount pole that is high of the true pole is a negative ME. |
| TF | −cos φ · sin H | sin φ · cos δ − cos φ · sin δ · cos H | Tube droop. Positive TF moves the optical axis toward the horizon by `TF · sin z` relative to the encoder. Zero at the zenith. |
| TX | −(sin φ · cos δ − cos φ · sin δ · cos H) | −cos φ · sin H | Flexure of the same magnitude at right angles to TF, along increasing cross-elevation. |
| FO | 0 | cos δ | Fork flexure, a declination bend that grows as the tube moves away from the pole. |
| DAF | 0 | s · cos δ | Declination-axis flexure on a German equatorial. Reverses with pier side. |
| IHP | s · cos δ | 0 | Hour-angle index that reverses with pier side. Not part of the default set. |
| IDP | 0 | s | Declination index that reverses with pier side. Not part of the default set. |
| HCES | sin H | 0 | Empirical first harmonic, sine, in the hour-angle direction on the sky. |
| HCEC | cos H | 0 | Empirical first harmonic, cosine. |
| PHH | sin H · cos δ | 0 | Periodic hour-angle error of amplitude PHH (an encoder-angle sine). |
| PDD | 0 | sin δ | Periodic declination error, fundamental in declination. |

TF and TX use the zenith direction in the equatorial frame,
`ẑ = (cos φ, 0, sin φ)`, with the star vector

```
X = cos δ · cos H
Y = −cos δ · sin H
Z = sin δ
```

so +Y is east and +X is the meridian point at zero declination. The hour-angle
and declination unit vectors on the sky are the normalized derivatives of
that vector. Droop is `TF · sin z` toward decreasing elevation, which makes
the mount's reported position higher than the solved position.

## Alt-az basis

`A` is azimuth from north toward east, `E` is elevation.

| Term | ξ | η | Meaning |
| --- | --- | --- | --- |
| IA | cos E | 0 | Azimuth index. |
| IE | 0 | 1 | Elevation index. |
| CA | 1 | 0 | Collimation against the elevation axis. Azimuth error `CA / cos E`. |
| NPAE | sin E | 0 | Azimuth and elevation axes not at a right angle. Azimuth error `NPAE · tan E`. |
| AN | −sin A · sin E | −cos A | Azimuth axis leans north by AN. |
| AW | cos A · sin E | −sin A | Azimuth axis leans west by AW. |
| TF | 0 | −cos E | Tube droop toward the horizon, magnitude `TF · cos E` = `TF · sin z`. |

## Harmonics

Periodic gear and encoder errors use sine and cosine pairs. `n` runs from 1
through 20. The term list shows orders 1 and 2. A higher order appears when
a suggested, saved, or fitted term set names it.

| Term | ξ | η | Meaning |
| --- | --- | --- | --- |
| XHnS | sin(n H) | 0 | Hour-angle sine harmonic of order n. |
| XHnC | cos(n H) | 0 | Hour-angle cosine harmonic of order n. |
| YDnS | 0 | sin(n δ) | Declination sine harmonic of order n. |
| YDnC | 0 | cos(n δ) | Declination cosine harmonic of order n. |
| AZnS | sin(n A) | 0 | Azimuth sine harmonic of order n. Alt-az only. |
| AZnC | cos(n A) | 0 | Azimuth cosine harmonic of order n. Alt-az only. |
| ELnS | 0 | sin(n E) | Elevation sine harmonic of order n. Alt-az only. |
| ELnC | 0 | cos(n E) | Elevation cosine harmonic of order n. Alt-az only. |

`HCES` and `HCEC` remain the order-1 hour-angle pair. A northern equatorial
ATCS file keeps the two largest hour-angle pairs as channels X1 and X2 and the
two largest declination pairs as Y1 and Y2. Each channel is a frequency, a
magnitude, and a phase.

## Default sets

- Equatorial fork: IH, ID, CH, NP, MA, ME, TF, FO
- German equatorial: IH, ID, CH, NP, MA, ME, TF, DAF
- Alt-az: IA, IE, CA, NPAE, AN, AW, TF

Any other term in the tables can be enabled by name. A term that belongs to
the other mount family is rejected.

## Refraction

Bennett's formula (G. G. Bennett, *Journal of Navigation* 35, 1982), with
`h` the elevation in degrees:

```
R_arcmin = 1.02 / tan(h + 10.3 / (h + 5.11))
R = R_arcmin · (P / 1010) · (283 / (273 + T_C))
```

`R` is then converted to arcseconds. It is the amount by which a star's
apparent elevation exceeds its geometric elevation.

If the header says refraction was not applied by the mount, the solved
catalog position sits about `R` lower in elevation than the mount report.
That vector is subtracted before the geometric fit:

```
ξ_ref = R · (ẑ · ê_H) / sin z
η_ref = R · (ẑ · ê_δ) / sin z
```

On an alt-az mount the same correction is `(ξ, η) = (0, R)`.

The optional term `REF` has a dimensionless coefficient and the basis
`(ξ_ref, η_ref)`. A coefficient of 1 is the standard refraction above.
Leave it off when the header already subtracted that vector.

States stored in the file:

- `none` — do not add or remove refraction (simulator and lab data).
- `applied` — the mount already applied refraction; the fitter does not subtract it.
- `not_applied` — subtract the standard vector above.

## Outliers, masks, and acceptance

Sigma clipping is iterative. After each fit, a point whose sky residual
`hypot(ξ, η)` exceeds `k` times the inlier RMS is marked rejected and kept.
A later restore clears only those automatic marks. A manual mask is a
separate flag and is not cleared by that restore.

Near-singularity comes from the singular values. A value smaller than
`1e-3` of the largest (or numerically zero) names the terms with a large
component in the matching right singular vector. Those terms are reported
as near-singular rather than given a misleading formal error.

For every free term that is not near-singular, the report flags:

- `does_not_lower_scatter` when refitting without the term fails to reduce
  the total RMS by more than one percent of the reduced model's RMS
- `under_3_sigma` when `|value / sigma| < 3`
- `correlated` when some other free term has `|correlation| > 0.90`

The fit also reports an exact leave-one-out sky RMS and

```
BIC = m ln(RSS / m) + p ln(m)
```

`m` is twice the number of points that remain after clipping, `RSS` is the
sum of squared sky residuals of those points, and `p` is the number of free
terms. All Helpful Terms adds a candidate only when BIC drops by at least 4, the
leave-one-out RMS falls, and no free-term correlation reaches 0.995.

## Handing coefficients to a controller

A fitted coefficient is the mount-minus-solved residual, in arcseconds.
That is the error. A correction that removes it has the opposite sign.
The northern equatorial ATCS mapping, the +/-1800 arcsec limit on the index
terms, and the INDI write safeguards are in `docs/controller-export.md`.

## References

- Small-angle axis rotations as used in published telescope-pointing analyses,
  including P. T. Wallace, "A rigorous algorithm for telescope pointing",
  *Proc. SPIE* 4848 (2002). The term names IH, ID, CH, NP, MA, ME, IA, IE,
  CA, AN, AW and the harmonic names are the generic names from that
  literature. The formulas above are the ones this program evaluates.
- G. G. Bennett, "The Calculation of Astronomical Refraction in Marine
  Navigation", *Journal of Navigation* 35, 255–259 (1982).
- Greenwich mean sidereal time from the polynomial in the *Explanatory
  Supplement to the Astronomical Almanac*.
- Local horizontal conversion from standard spherical astronomy (hour angle
  and declination to azimuth and elevation).
