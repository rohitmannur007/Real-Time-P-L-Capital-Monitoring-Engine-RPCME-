# BRMS — Bank Risk Management Simulation

[![LICENSE](https://img.shields.io/badge/license-SEE--LICENSE-blue)](./LICENSE)

BRMS is an educational simulation tool that gives users a hands-on understanding of banking risk management. It lets you run multi-day simulations of banking and trading books, react to realistic risk scenarios, and analyse the effect of decisions on financial statements, regulatory capital and liquidity.

> **Note:** This repository is intended for educational and research use and is under active development.

---

## Key features

* Simulate banking & trading books containing mortgages, HTM/FVOCI/FVTPL securities, loans and other common instruments.
* Daily scenario engine that ingests macro inputs (yield curves, market shocks) and advances the simulation day-by-day.
* Automatic IFRS accounting of positions and P&L reporting.
* Basel III style regulatory checks: capital adequacy, liquidity ratios, and RWA calculations using selectable approaches.
* Interactive decision-making: users can adjust exposures and apply risk mitigation strategies during the run.
* Final performance summary with P&L, capital impact, liquidity outcomes and scenario-level analytics.

---

## How it works

A simulation starts from a predefined set of balance-sheet and trading-book positions. Each day the engine applies scenario-driven market movements (for example yield curve shifts), revalues positions under IFRS rules, and updates accounting entries. Capital and liquidity metrics are computed at each step (Basel III-style), and users may change positions or hedges which are then reflected in subsequent days. At the end of the simulation a consolidated performance report is produced.

---

## Screenshots

Here are example screenshots of the graphical user interface (taken during development):

![GUI Demo 1](docs/images/GUI-demo1-2025-01-30.png)

![GUI Demo 2](docs/images/GUI-demo2-2025-01-30.png)

![GUI Demo 3](docs/images/GUI-demo3-2025-01-31.png)

---

## Quick start

> These are generic steps — adapt commands to your repository structure.

### Prerequisites

* Python 3.10+ (or compatible runtime)
* `pip` (or `poetry`/`pipenv`) to install python dependencies
* Optional: Docker (if using the provided Dockerfile)

### Install

```bash
# clone the repository
git clone <your-repo-url>
cd <your-repo-folder>

# create virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate   # on macOS / Linux
.venv\Scripts\activate     # on Windows (PowerShell)

# install dependencies
pip install -r requirements.txt
```

### Run

The project contains a GUI front-end and a simulation engine. Replace `app.py` below with the actual entrypoint for your repo.

```bash
# common options — choose the one that matches this repo
python app.py
# or, if the GUI uses Streamlit:
streamlit run app.py
# or, if using Dash/Flask:
python -m brms
```

If a Dockerfile is included you can build and run the container:

```bash
# build
docker build -t brms:latest .
# run
docker run --rm -p 8501:8501 brms:latest
```

---

## Configuration & data

* `config/` — place configuration files (scenario definitions, calibration parameters) here.
* `data/` — stores sample input datasets (yield curves, initial book snapshots, historical market data).
* `docs/images/` — GUI screenshots and visual assets (already referenced above).

> Tip: Keep sample scenarios and data small for quick testing. Add larger historical files only when performing full backtests.

---

## Project structure (suggested)

```
├─ README.md
├─ LICENSE
├─ requirements.txt
├─ app.py               # or your framework entrypoint
├─ brms/                # core python package
│  ├─ engine.py         # simulation engine
│  ├─ accounting.py     # IFRS accounting & P&L
│  ├─ regulatory.py     # capital & liquidity metrics
│  └─ ui/               # GUI components
├─ config/
├─ data/
└─ docs/
   └─ images/
```

Adjust this to reflect the actual layout of your repository.

---

## Development & testing

* Follow the repository's linting and formatting rules (e.g. `black`, `ruff`, `isort`).
* Unit tests should cover the simulation engine, accounting rules, and RWA calculations.
* Use smaller, deterministic scenarios for automated tests to ensure reproducibility.

---

## Roadmap (suggestions)

* Add Monte Carlo macro-scenario generation and stress-testing modules.
* Expand instrument coverage (derivatives, securitisations).
* Add user roles and multi-user sessions for classroom use.
* Integrate with interactive teaching materials and auto-grading for assignments.

---

## Citing / academic use

If you use BRMS in teaching or research, please cite the repository and include a link to the repository in your materials. For questions about reproducing experiments, open an issue in the repository.

---

## Contributing

Contributions are welcome. Please follow standard GitHub workflow: fork → feature branch → pull request. Use issues to discuss larger design or feature requests before implementing.

---

## License

See `LICENSE` in this repository for licensing details.

---

## Contact

For questions or to report bugs, please open an issue in this repository.
