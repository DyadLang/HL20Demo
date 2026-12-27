# Subsonic trim solver validation

Validated on 2026-12-27 with Dyad CLI 3.6.0 and `julia +dyad-3.6.0`
(Julia 1.13.4), `JULIA_NUM_THREADS=4`, `JULIA_PKG_GC_AUTO=false`.
Base: `9c27bedd4718`.

`TestHL20SubsonicSim` and the `TestHL20Subsonic` trim snapshot test now
select Rodas5P. Both retain `reltol = abstol = 1e-6`.
`dyad compile` succeeded; unrelated differences from the installed CLI were
excluded, retaining only the generated solver defaults.

Only `TestHL20Subsonic_trim_sig0.ref` through `sig3.ref` were refreshed,
by running the generated trim test with `DYAD_UPDATE_REFS=1`.
No other reference changed.

For accuracy validation, solve the same analysis using
`TestHL20SubsonicSim(alg=ODEAlg.Rodas5P(), reltol=1e-10, abstol=1e-10)`
and `rebuild_sol`. Evaluate its signals at the 100 snapshot times
(0 through 10 seconds). The denominator is the maximum minus minimum of
each tight-reference signal on that same grid. Each entry below is
`100 * maximum(abs.(snapshot - reference)) / range(reference)`.
Old values are the committed base snapshots; new values are the refreshed
snapshots. The tight solve returned `Success`.

| Signal | Old max deviation (% range) | New max deviation (% range) |
| --- | ---: | ---: |
| vehicle.ALPHA_DEG | 0.9273822385 | 0.02434050700 |
| vehicle.NZ | 1.748823265 | 0.04587874639 |
| vehicle.QBAR | 0.01334450792 | 0.0002999312814 |
| vehicle.POS_3 | 0.00004303069508 | 0.000001103167691 |

`Pkg.test(; allow_reresolve=false)` passed, including the full package suite:

```text
Test Summary: | Pass  Total   Time
`HL20Demo`    | 1549   1549  29.8s
Test Summary:          | Pass  Total  Time
HL-20 aerodynamic core |   20     20  0.6s
     Testing HL20Demo tests passed
```

Total: 1569/1569 package assertions. The validation script was temporarily
included before the package tests to access their test environment; its
trim-refresh, accuracy and retcode assertions also passed. It was removed
after validation.

All five default transient analyses returned `Success`:
`TestGravityOnlySim`, `AeroSweepTransient`, `TestHL20SubsonicSim`,
`TestControllersSim`, `TestHL20FullSystemSim`.
