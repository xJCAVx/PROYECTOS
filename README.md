# Derivatives Pricing Calculator (Binomial Model)

Interactive web app that **prices options from scratch with a binomial tree model** and shows the **dynamic replicating (hedging) portfolio at every node**.

**Live demo:** https://proyecto-derivados.streamlit.app/

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

## Features

- **Instruments** — European and American calls and puts, and digital (binary) options, both Cash-or-Nothing and Asset-or-Nothing.
- **Underlying** — With no dividends or with a continuous dividend yield.
- **Tree constructions** — General, recombining, and multiplicative.
- **Pricing** — Builds the underlying and derivative trees node by node under no-arbitrage, derives the risk-neutral probabilities, and prices by backward induction.
- **Hedging** — Computes the replicating portfolio at each node: Δ (units of the underlying) and B (position in the risk-free bond).
- **American options** — Detects and flags the nodes where early exercise is optimal.
- Discrete- or continuous-time discounting, and an interactive Plotly visualization of the price and hedging trees with editable nodes / up–down factors.

## Run locally

```bash
git clone https://github.com/xJCAVx/PROYECTOS.git
cd PROYECTOS/Derivados
pip install streamlit plotly pandas scipy
streamlit run Visual.py
```

## Project structure

- `Visual.py` — Streamlit UI (entry point)
- `Funciones_y_Clases.py` — core classes and pricing logic (underlying, derivatives, binomial trees, hedging)
- `Funcionamiento_Streamlit.py` — session-state helpers
- `Graficos.py` — Plotly tree visualization
