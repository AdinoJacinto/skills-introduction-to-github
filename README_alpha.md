# 🤖 Automated Alpha Generation — WorldQuant Brain + Gemini API

This guide explains how to use the **`alpha_generation_gemini.ipynb`** notebook to
automatically generate, simulate and refine quantitative alpha factors for the
[WorldQuant Brain](https://platform.worldquantbrain.com) platform using the
**Google Gemini API** as the LLM engine.

---

## What this does

```
Gemini API  →  alpha expression ideas  →  WorldQuant Brain API  →  simulation metrics
    ↑                                                                        |
    └────────────── feedback (Sharpe, fitness, turnover) ───────────────────┘
```

1. **Gemini generates alpha expressions** in WorldQuant Brain's expression language
   (e.g. `rank(ts_mean(returns, 20) - ts_mean(returns, 5))`)
2. Expressions are **submitted to WorldQuant Brain** for full back-test simulation
3. Simulation results are fed back to Gemini, which **refines underperforming alphas**
4. High-quality alphas are surfaced in a results DataFrame

---

## Quick start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Create a `.env` file (never commit this)

```bash
# .env  ← create this file in the repo root
GEMINI_API_KEY=AIza...your_key_here...
WQB_EMAIL=you@example.com
WQB_PASSWORD=your_wqb_password
```

Get a free Gemini API key at <https://aistudio.google.com/app/apikey>.  
Sign up for WorldQuant Brain at <https://platform.worldquantbrain.com>.

### 3. Launch Jupyter and open the notebook

```bash
jupyter notebook alpha_generation_gemini.ipynb
```

### 4. Run the cells in order

| Cell section | What you need |
|---|---|
| Sections 1–5 (alpha generation) | Gemini API key only |
| Sections 6–9 (simulation) | Gemini API key **+** WQB account |
| Section 10 (quick demo) | Gemini API key only |

---

## Key concepts

### Alpha expressions

WorldQuant Brain alphas are single-line mathematical expressions over price,
volume, and fundamental data. Examples:

```
rank(ts_mean(returns, 20))                              # 20-day momentum
-rank(delta(close, 1))                                  # 1-day mean reversion
rank(correlation(rank(volume), rank(close), 5))         # volume-price correlation
rank(-stddev(returns, 20))                              # low-volatility signal
```

The Gemini system prompt in the notebook teaches the model the operator syntax
and output format, so you receive machine-parseable JSON ready for the API.

### Iterative refinement

`auto_refine_loop()` repeatedly:
1. Simulates the current expression
2. Checks whether Sharpe ≥ `target_sharpe`
3. If not, sends the Sharpe / turnover feedback to Gemini and receives an
   improved expression
4. Repeats up to `max_iterations` times

### Batch screening

`batch_generate_and_filter()` lets you sweep across multiple trading themes,
generate several candidates each, simulate all of them, and return only those
passing your `min_sharpe` and `min_fitness` thresholds.

---

## Customisation tips

- **Change the theme** — edit the `THEME` variable in Section 7 to explore
  different signal families (`"earnings quality"`, `"insider buying"`, etc.)
- **Tune Gemini creativity** — lower `temperature` (e.g. `0.3`) for more
  conservative expressions; higher (e.g. `1.0`) for more creative ones
- **Adjust simulation settings** — the `payload` dict in `WorldQuantBrainClient.simulate()`
  exposes universe, delay, decay, neutralisation, and truncation settings
- **Schedule it** — wrap the pipeline in a cron job or GitHub Actions workflow
  to generate fresh candidates every night

---

## File structure

```
.
├── alpha_generation_gemini.ipynb   # main notebook
├── requirements.txt                # Python dependencies
├── README_alpha.md                 # this file
└── .env                            # your secrets (never committed)
```

---

## Security notes

- Your API keys are loaded from environment variables / `.env` — **never**
  hard-code them in the notebook
- `.env` is already covered by the `.gitignore` pattern for secret files;
  double-check before pushing
- WorldQuant Brain credentials give access to your account — treat them like
  a password

---

*Built with Google Gemini API (`gemini-1.5-flash`) and the WorldQuant Brain REST API.*
