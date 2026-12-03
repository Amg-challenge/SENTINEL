# 🛡️ Sentinel · back-end (engine, simulation, API)

> When the bank sees something strange, it calls the right person: the one you trust.

Sentinel is a white-label module for banks. A person **chooses** to activate it and names a **trusted contact**. When an unusual operation happens - a cash withdrawal at the counter or a transfer to a new or foreign account - it is put **on hold** until the contact confirms it. Opening the safe deposit box is never held (access is already protected): it is only a warning sign that makes a cash withdrawal on the same day more likely to be checked. If the contact stops it, the case goes to the bank, which speaks with the client and decides: the contact has no final veto. Sentinel **does not replace the bank's antifraud system** (e.g. NetGuardians): it receives its alerts and adds the missing link, the verification by a person who really knows the client.

Product rules implemented in the code (document v6):

- **Consent first:** nothing happens without the person's explicit activation.
- **The contact never sees the account:** they can only confirm the flagged operation, or stop it and ask the bank to check (`workflow.esito_contatto`). A stop is not a veto: the bank decides with the client.
- **Conflict of interest:** if the contact initiated the operation, benefits from it, holds a power of attorney or co-holds the account, they cannot approve it - the case goes to the bank (`sentinel/workflow.py`).
- **Response window:** if the contact does not answer within 30 minutes, the bank takes over.
- **Anti-coercion (proposed rule):** switching Sentinel off or changing the rules takes effect only after **72 hours**, and the contact is told at once. Whether a delay on revoking the client's instruction is legally valid must be agreed with the bank and its lawyers.
- **Scope (revised 03.12.2026, after the professor's feedback):** cash and transfers can be held. A safe-deposit-box visit is never held - access is already protected and the bank cannot judge the contents - but it raises the score of a cash withdrawal on the same day (`model.NON_SOSPENDIBILI`, `cassetta_oggi`). Card payments stay with the bank's card antifraud.

The prototype builds on the first version written by Stefano (interface, workflow, scoring formula), extended with the v6 features (channels, safe-deposit-box signal, power of attorney, foreign transfers) and a portfolio simulation that measures the numbers used in the pitch.

---

## Quick start (from this `backend/` folder)

```bash
python -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt    # requirements.txt alone = what Railway installs
uvicorn api.main:app --reload          # the API on http://localhost:8000 (docs: /docs)
python -m pytest -q                    # contract and API tests
python scripts/export_demo_data.py     # refresh data/demo.json and the front-end fallback
python scripts/simula_portafoglio.py   # portfolio simulation (~15 min) -> results/
streamlit run app.py                   # internal analysis tool (not the pitch demo)
```

No installation: on GitHub, **Code → Codespaces → Create codespace**, then `cd backend` and the same commands.

## The API (`api/`)

A thin, stateless FastAPI layer over the engine, deployed on Railway. Endpoints and JSON shapes: [`../docs/api.md`](../docs/api.md). Logic in `api/service.py` (testable without a server), routes in `api/main.py`. Deployment: `Procfile`, `railway.json`, `.python-version`; `data/demo.json` is pre-computed so the API starts instantly.

## The internal Streamlit tool (`app.py`)

The pitch demo now lives in `../frontend/` (React). The Streamlit app stays as an internal tool to explore the engine and the appendix analysis.

| Screen | What the jury sees |
|---|---|
| 1 · Protected person | Consent, choice of the contact, what the contact can and cannot do, 72-hour delay on revocation |
| 2 · Bank counter | The operation on hold, the score and **why** it was paused |
| 3 · Trusted contact | The notification on the phone, confirm / stop and ask the bank, 30-minute window |
| 4 · Bank case queue | Conflict-of-interest and unanswered cases |
| Appendix · Analysis | Cost curve, ROC, operational load, three populations |

Five scenarios: fake police officer (cash at the counter, the hero story), fake grandchild (transfer abroad), safe deposit box then cash (CHF 4,000: held only because of the box visit), internal abuse by the contact, flagged by the bank's antifraud. The *Demo controls* in the sidebar simulate the clocks (30 minutes, 72 hours) on stage.

## Structure and owners

| File | What it does | Owner | Branch |
|---|---|---|---|
| `sentinel/model.py` | Engine: **when** to involve the contact; explainable score | Utente 1 | `modello` |
| `sentinel/workflow.py` | **Who** verifies: contact or bank; 30-minute window; 72 hours | Utente 1 | `modello` |
| `notebooks/calibrazione.ipynb`, `results/calibration_report.md`, `results/figures/` | Calibration on public sources, threshold, ROC, sensitivity, robustness of the weights | Utente 1 | `modello` |
| `sentinel/profiles.py` | Synthetic data: populations, legitimate behaviour, three threats, portfolio | Utente 2 | `dati-economia` |
| `sentinel/economics.py` | Threshold, cost curve, ROC, cost to serve, link to the unit economics | Utente 2 | `dati-economia` |
| `scripts/simula_portafoglio.py`, `results/` | Portfolio simulation and report | Utente 2 | `dati-economia` |
| `api/` | HTTP API for the front-end (contract: `docs/api.md`) | Utente 1 + 2 | `modello` / `dati-economia` |
| `scripts/export_demo_data.py`, `data/` | Pre-computed demo data and the front-end fallback | Utente 2 | `dati-economia` |
| `app.py`, `.streamlit/` | Internal analysis tool | Utente 3 | `interfaccia` |
| `../frontend/` | The pitch demo (React, Vercel) | Utente 3 | `interfaccia` |
| `../pitch/` | Reference documents (v6, work plan), deck | Utente 4 | — |
| `../docs/project-diary.pdf` | Group diary (required for the written deliverable) | everyone | — |
| `tests/` | Contract tests (engine) and API tests | everyone | — |

## Contracts (change only with the group's agreement)

Data columns: `data, canale, importo, beneficiario, nuovo_beneficiario, estero, avviata_da, alert_banca, frode_reale`
with `canale` in `sportello | bancomat | cassetta | bonifico | carta`.

```python
# profiles (Utente 2)
genera_storico(cfg, giorni=365, seed=0, ha_procuratore=False) -> DataFrame
inietta_frode(storico, minaccia="truffa_esterna", seed=0, importo=None) -> DataFrame
genera_frodi_simulate(n=300, seed=1, mix=None) -> DataFrame
genera_portafoglio(n_clienti=300, mix_popolazione=None, prob_frode=0.01, ...) -> DataFrame

# model (Utente 1)
adatta_baseline(storico) -> Baseline
punteggio(tx, base) -> float              # one operation, in [0, 1]
punteggia(df, base) -> np.ndarray
spiega(tx, base) -> list[(reason, contribution)]

# workflow (Utente 1)
instrada(operazione, contatto) -> (destination, reason)        # "contatto" | "banca"
decidi(operazione, punteggio, soglia, contatto, alert_esterno=False) -> Decisione
destinazione_finale(operazione, contatto, risponde, minuti_trascorsi=0.0) -> (destination, reason)
richiesta_revoca(ora=None) -> dict

# economics (Utente 2)
curva_costo(score_legit, score_frode, par) -> (DataFrame, threshold)
curva_roc(score_legit, score_frode) -> (DataFrame, auc)
punteggia_portafoglio(portafoglio) -> DataFrame
calibra_soglia(scored, prevalenza_reale=0.01, costo_falso_allarme=5.0) -> (DataFrame, threshold)
stima_alert(scored, soglia, par=None, p_non_risposta=0.15) -> dict      # per customer
importo_protetto(scored, soglia) -> dict
unit_economics_banca(scenario, cost_to_serve) -> dict                    # v6, page 3
```

## How we work

1. Everyone works **only on their own branch** and their own files.
2. Before a Pull Request: `python -m pytest -q` must pass.
3. Pull Request to `main` every 2-3 days; someone else reviews and approves it.
4. To change a signature: agree in the group first, then change it together with its test.
5. One source of truth for the pitch: the documents in `../pitch/`.

## Simulation results (threshold 0.50, updated 03.12.2026)

| | Simulation | v6 assumption |
|---|---|---|
| Alerts per client per year | 1.09 (range 1.09 - 1.22) | ~1.5 |
| Escalated to the bank (conflict, no answer, or stopped by the contact) | 19% (19 - 21%) | ~20% |
| Cost to serve per client per year | CHF 5.57 (CHF 5.57 - 6.35) | CHF 7 (kept, prudent) |
| Bank's LTV/CAC, base scenario | 7.8x | 7.4x |
| Fraud episodes caught / money protected (synthetic data) | 87% / 95% | — |

The v6 assumptions hold: v6 can keep CHF 7 as the cost to serve. Report, API `/stats` and `notebooks/calibrazione.ipynb` use the same simulated books, so they show the same numbers. Details, sensitivity and the numbers for the deck: `results/simulation_report.md`.

---
*All data are synthetic: no real customer data.*
