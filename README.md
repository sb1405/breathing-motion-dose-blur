# Breathing-motion dose blur

How real, irregular patient breathing blurs radiotherapy dose, compared with the idealised breathing assumed by the standard convolution model (Lujan et al. 1999).

## Status
Phase 1 (Dec 2026): reproduce the convolution model (static dose ⊗ motion PDF) and validate it against analytic results.

## Plan
1. Reproduce the classic convolution model and check it against analytic results.
2. Load and clean real breathing traces (RespDB, Wimmert et al. 2024).
3. Main result: coverage loss under real vs idealised breathing, across patients.
4. Where the model breaks: few-fraction SBRT.
5. Uncertainty, limitations, write-up.

## Setup
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Data
Breathing signals come from the open RespDB database (CC BY 4.0). The database file is **not** in this repo. Download it separately and place it in `data/`.

- Wimmert et al., *Medical Physics* 51(5):3173–3183 (2024), doi:10.1002/mp.17038
- Lujan et al., *Medical Physics* 26(5):715 (1999)
