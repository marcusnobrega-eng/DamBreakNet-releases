# DamBreakNet 1.2.0

New trained models for the version of the paper "DamBreakNet: A Hydrograph-Conditioned
Convolutional Neural Network for Dam-Break Flood Mapping" built on full-momentum reference
simulations. For non-commercial use.

## Files

- `DamBreakNet_v1.2.0.zip`: the QGIS plugin, with the engine, the three trained models and two
  prepared demo dams (Pirapama and Nilo Coelho). Install it with QGIS "Install from ZIP".
- `environment.yml` and `requirements.txt`: only if you manage the engine's Python yourself.

## New in 1.2.0

### Models trained on full-momentum simulations

The three DamBreakNet models (seeds 11, 22 and 33) are retrained on full-momentum HydroPol2D
simulations of the same 382 SNISB dams, with the same architecture and inputs. On the 34 test dams
from basins they never saw, the median critical success index for flood extent is 0.70 and the
median depth error is 0.53 m. The plugin's maps of both demo dams match the paper's maps to
rounding.

### Flood domains to 20 km or the sea

The flood domain of a new dam now runs 20 km downstream of the dam. It stops earlier only where the
river reaches the sea. Lakes and reservoirs downstream no longer stop it. This is the rule of the
paper's simulations. Dams prepared with an earlier version keep their domain; prepare them again to
get the new one.

### Text

The panel, the guide and the PDF report state the domain rule and the new test scores.

## Good to know

- Everything else works as in 1.1.0: the risk report, the PDF summary, and dams outside Brazil.
- Tested on macOS with QGIS 3.44 on the two demo dams. Windows and Linux are not tested yet.
