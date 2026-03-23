# Probabilistic Seismic Hazard Analysis — Southern California

[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![OpenQuake](https://img.shields.io/badge/OpenQuake-3.18-red)](https://github.com/gem/oq-engine)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Data: GEM](https://img.shields.io/badge/Data-GEM%20Active%20Faults-orange)](https://www.globalquakemodel.org/gem-maps/global-active-faults-database)

A complete Probabilistic Seismic Hazard Analysis (PSHA) for the Southern California / Basin and Range Province using the GEM OpenQuake Engine — the same platform used by national governments, the World Bank, and the global insurance industry. Outputs include PGA and Sa(1.0s) hazard curves, uniform hazard spectra, and M-R-ε disaggregation for critical infrastructure sites.

---

## Scientific Background

PSHA quantifies the probability that ground motion will exceed a given level at a site within a specified time period. The fundamental equation integrates over all possible earthquake sources, magnitudes, and distances:

```
λ(IM > im) = Σᵢ νᵢ ∫∫ P(IM > im | m, r) · f_M(m) · f_R(r) dm dr
```

where:
- λ is the annual rate of exceedance
- νᵢ is the rate of earthquakes on source i
- P(IM > im | m, r) is the ground motion prediction equation (GMPE)
- f_M, f_R are the magnitude and distance probability density functions

This analysis characterizes hazard at **475-year** and **2475-year return periods** (10% and 2% probability of exceedance in 50 years) — the standard engineering benchmarks for life-safety and collapse-prevention design levels.

### Study Region
Southern California, bounded by 32.5–36.0°N, 120.0–115.0°W. This region includes:
- The Los Angeles Basin (population ~13 million)
- Geothermal development zones (Salton Sea, Coso)
- Major pipeline infrastructure (ARCO, Kinder Morgan)
- Offshore energy platforms (Santa Barbara Channel)

### Source Model
Five major fault sources modeled as simple fault sources, plus a gridded seismicity background model:

| Fault | Type | Slip Rate (mm/yr) | Max Mw |
|-------|------|-------------------|--------|
| San Andreas (Southern) | Right-lateral strike-slip | 20 | 7.9 |
| San Jacinto | Right-lateral strike-slip | 19 | 7.3 |
| Garlock | Left-lateral strike-slip | 7 | 7.4 |
| Elsinore | Right-lateral strike-slip | 5 | 7.2 |
| Palos Verdes | Right-lateral strike-slip | 3 | 7.1 |

### GMPE Logic Tree
| Model | Region | Weight |
|-------|--------|--------|
| Boore et al. (2014) BSSA14 | Active shallow crust | 0.33 |
| Campbell & Bozorgnia (2014) CB14 | Active shallow crust | 0.33 |
| Chiou & Youngs (2014) CY14 | Active shallow crust | 0.34 |

---

## Repository Structure

```
03-openquake-psha/
├── openquake_inputs/
│   ├── job.ini                      # OpenQuake calculation configuration
│   ├── source_model.xml             # NRML fault and area source model
│   ├── gsim_logic_tree.xml          # GMPE logic tree
│   ├── source_model_logic_tree.xml  # Source model logic tree
│   └── sites.csv                    # Site grid (0.1° spacing)
├── src/
│   ├── build_source_model.py        # Auto-generate XML from GEM fault database
│   ├── run_psha.py                  # OpenQuake job submission and monitoring
│   ├── process_results.py           # HDF5 output parsing and hazard curve extraction
│   ├── disaggregation.py            # M-R-ε disaggregation analysis
│   └── visualization.py             # Hazard maps and curves
├── scripts/
│   ├── 01_download_fault_data.py
│   ├── 02_build_inputs.py
│   ├── 03_run_openquake.py
│   └── 04_analyze_results.py
├── docker-compose.yml               # OpenQuake Engine containerized deployment
├── results/
│   ├── hazard_curves/
│   ├── hazard_maps/
│   └── disaggregation/
├── docs/
│   ├── methodology.md
│   ├── site_hazard_report.md
│   └── data_sources.md
└── config/
    └── config.yaml
```

---

## Data Sources

| Dataset | Source | Access |
|---------|--------|--------|
| GEM Global Active Faults | [globalquakemodel.org](https://www.globalquakemodel.org/gem-maps/global-active-faults-database) | Open (GitHub) |
| UCERF3 fault parameters | [USGS/CGS](https://pubs.usgs.gov/of/2013/1165/) | Open |
| USGS NSHM 2023 | [USGS](https://www.usgs.gov/programs/earthquake-hazards/national-seismic-hazard-maps) | Open API |
| Historical seismicity | USGS ComCat | Open FDSN API |
| Infrastructure layers | US EIA, PHMSA | Open |

---

## Getting Started

### Option 1: Docker (Recommended)

```bash
git clone https://github.com/kalchikee/openquake-psha.git
cd openquake-psha
docker-compose up -d
docker exec -it openquake bash
cd /home/user/openquake-psha
python scripts/03_run_openquake.py
```

### Option 2: Local Installation

```bash
pip install openquake.engine
git clone https://github.com/kalchikee/openquake-psha.git
cd openquake-psha
pip install -r requirements.txt
python scripts/01_download_fault_data.py
python scripts/02_build_inputs.py
oq engine --run openquake_inputs/job.ini
python scripts/04_analyze_results.py
```

---

## Key Results

**475-year PGA (10% in 50yr):**
- Los Angeles Basin: 0.45–0.65 g (consistent with USGS NSHM 2023)
- Salton Sea geothermal zone: 0.55–0.70 g
- San Diego metro: 0.30–0.45 g

**2475-year PGA (2% in 50yr):**
- Los Angeles Basin: 1.0–1.4 g
- Near San Andreas fault trace: 1.5–2.0 g

**Disaggregation (Los Angeles Basin site):**
The 475-year PGA hazard is dominated by M6.5–7.5 earthquakes at distances 10–50 km, corresponding to the San Andreas and San Jacinto fault systems. The controlling scenario earthquake is Mw 7.2 at 25 km, providing input for deterministic scenario analysis.

**NSHM Comparison:** PGA values agree within 15% of USGS NSHM 2023 for all but the highest-hazard near-fault sites, where our single-fault source model underestimates the UCERF3 multi-fault rupture contribution.

---

## Energy Sector Applications

This analysis workflow is directly applicable to:
- **Geothermal development** (Salton Sea, Coso): Site characterization and wellbore integrity assessment
- **Pipeline routing** (ARCO, Kinder Morgan): Fault setback and seismic design load specification
- **Offshore platforms** (Santa Barbara Channel): Deck equipment seismic qualification
- **Insurance pricing** (AAL calculation): Annualized average loss for portfolio risk modeling

See [docs/site_hazard_report.md](docs/site_hazard_report.md) for a full technical report in consulting deliverable format.

---

## License

MIT License. See [LICENSE](LICENSE).

---

## References

- Boore, D.M. et al. (2014). NGA-West2 equations for predicting PGA, PGV, and 5%-damped PSA. *Earthquake Spectra*, 30(3), 1057–1085.
- Field, E.H. et al. (2014). Uniform California Earthquake Rupture Forecast, Version 3 (UCERF3). *BSSA*, 105(2A), 511–543.
- Pagani, M. et al. (2014). OpenQuake-engine: An open hazard (and risk) software for the global earthquake model. *Seismological Research Letters*, 85(3), 692–702.
- Petersen, M.D. et al. (2023). 2023 US National Seismic Hazard Model. *Earthquake Spectra*.
