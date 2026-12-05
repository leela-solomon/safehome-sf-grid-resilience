#Safehome Thermal Building Model

A physics-based thermal model that estimates how long a home stays safe to shelter in when the power goes out after an earthquake, during a heat wave or a cold snap.

Status: In development. Results, validation figures and usage examples will be added as each milestone is completed.

##Problem
If the power goes out after an earthquake, how many hours does this home stay within a safe indoor temperature range?

This metric is known as passive survivability. It links seismic risk to thermal risk and turns both into a number residents can act on: shelter in place, or plan to relocate.

This model is being developed as a thermal hazard layer for SafeHome, an SF Civic Tech hazard-mapping project covering earthquake, tsunami and liquefaction risk.

##Approach
1. Physics core
Lumped resistance-capacitance (RC) thermal network models (2R2C / 3R2C) for representative home archetypes
Governing heat-balance equations solved as ODEs in Python (SciPy)
Captures envelope conduction, infiltration, solar gains, internal thermal mass and occupant gains with no active heating or cooling
2. Inputs
Weather: hourly typical-year (TMY/EPW) data plus historical extreme heat and cold events
Building archetypes: construction era, wall and roof assemblies, insulation, window-to-wall ratio, orientation and floor area, informed by published building-stock assumptions (e.g. NREL ResStock)
3. Outputs
Indoor temperature over time after a power outage
Hours until indoor conditions exceed heat-risk or cold-risk thresholds
Uncertainty ranges for each archetype and scenario
4. Validation
Comparison against EnergyPlus (via OpenStudio) for selected archetypes
Reported error metrics (e.g. RMSE, CV(RMSE)) and comparison plots
5. Calibration with measured data (planned)
Indoor temperature logging from low-cost sensors
Parameter estimation by least squares, with Kalman filtering as a later extension
The project will be described as a digital twin only once it is calibrated against measured data
6. Surrogate model (planned)
Machine-learning surrogate trained on a large set of simulation runs
Enables fast, map-scale risk estimates for SafeHome

##Repository structure
safehome-thermal-building-model/
├── data/
│   ├── weather/          # EPW / TMY and extreme-event weather files
│   └── archetypes/       # Building archetype parameter sets
├── src/
│   └── thermal_model/
│       ├── rc_network.py     # RC model definitions and ODE system
│       ├── weather.py        # Weather loading and preprocessing
│       ├── archetypes.py     # Archetype definitions
│       ├── scenarios.py      # Outage and extreme-weather scenarios
│       └── metrics.py        # Survivability metrics and thresholds
├── validation/           # EnergyPlus comparison workflows and results
├── notebooks/            # Exploratory analysis and figures
├── tests/                # Unit tests
├── requirements.txt
└── README.md
Getting started

Requires Python 3.11 or later.

bash
git clone https://github.com/<your-username>/safehome-thermal-building-model.git
cd safehome-thermal-building-model
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

Usage examples will be added once the core model API is stable.

##Roadmap
[ ] Define archetypes and safety thresholds
[ ] Implement RC network model and outage scenarios
[ ] Validate against EnergyPlus for 3-4 archetypes
[ ] Add uncertainty analysis
[ ] Calibrate against measured indoor temperature data
[ ] Train and evaluate a surrogate model
[ ] Export results as a map-ready layer for SafeHome
[ ] Publish a short technical write-up

##Limitations
Lumped RC models trade spatial detail for speed and transparency. They do not resolve room-by-room or multizone effects.
Archetypes represent typical homes, not any specific address.
San Francisco's mild climate makes extreme heat events rare. Scenarios are chosen deliberately and stated explicitly.
Results are for planning and education only. They are not a substitute for professional engineering assessment or official emergency guidance.

##Author
Leela Solomon Founder and lead, SafeHome (SF Civic Tech) M.S. Civil and Environmental Engineering (Energy), Stanford University.
