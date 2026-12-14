# Receiver diagnostics for offline data

| Stage | Evidence to retain | Diagnostic question |
| --- | --- | --- |
| Input | Sample format, sample rate and intermediate frequency | Are units, scaling and sample order consistent? |
| Acquisition | Satellite identifier, candidate code phase and Doppler | Does the candidate persist across neighbouring blocks? |
| Tracking | Lock indicators and time series of residuals | Is the channel stable across the chosen interval? |
| Navigation message | Timing and parity flags | Are epochs consistent across channels? |
| Position solution | Number of usable channels and residual statistics | Does removing an outlier change the estimate materially? |

## Validation plan

Use an authorised offline reference recording with documented receiver settings and known timing. Compare intermediate outputs before comparing final positions. Separate coordinate-frame conversions from the navigation solution and check time scales explicitly.

A single position fix cannot establish accuracy. A future report should include observation duration, availability and a distribution of errors against a reference, with identifying coordinates removed.

## Attribution

SoftGNSS and GNSS signal simulator packages are separate upstream projects. Their local source trees and sample data are not redistributed here. This project has no affiliation with the GNSS-SDR software project.
